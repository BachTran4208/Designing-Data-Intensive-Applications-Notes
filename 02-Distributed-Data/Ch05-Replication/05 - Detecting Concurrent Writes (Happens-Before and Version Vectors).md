---
tags:
  - ddia
  - replication
  - concurrency
  - happens-before
  - version-vectors
  - lww
  - siblings
part: "Part II - Distributed Data"
chapter: "Ch05"
status: complete
aliases:
  - Detecting Concurrent Writes
  - Last Write Wins
  - Happens-Before
  - Version Vectors
  - Dotted Version Vectors
related:
  - "[[Ch05 - Replication]]"
  - "[[03 - Multi-Leader Replication]]"
  - "[[04 - Leaderless Replication (Dynamo-Style)]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
---

# 05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)

> [!important] Core Principle (Nguyên lý cốt lõi)
> Trong các hệ thống Dynamo-style (và multi-leader), nhiều client có thể ghi đồng thời vào cùng một key, khiến các gói tin đến các node theo thứ tự khác nhau. Nếu dùng **Last Write Wins (LWW)** dựa trên đồng hồ, dữ liệu sẽ bị vứt bỏ âm thầm. Để không mất dữ liệu, hệ thống phải phân biệt được đâu là hai thao tác có quan hệ nhân quả (**happens-before**) và đâu là hai thao tác **đồng thời (concurrent)** — dựa trên định nghĩa của Leslie Lamport và thuật toán **Version Vectors** (như *Dotted Version Vectors* trong Riak) — để giữ lại các phiên bản song song (**siblings**) cho tầng ứng dụng hoặc CRDTs gộp lại.

---

## 1. Bối cảnh & Bài toán: Ghi đồng thời trong Dynamo-Style

Các cơ sở dữ liệu Dynamo-style cho phép nhiều client cùng ghi vào một key, nên xung đột xảy ra ngay cả khi dùng *strict quorum* (hoặc trong quá trình *read repair* / *hinted handoff*). Do độ trễ mạng biến thiên và lỗi cục bộ, các sự kiện có thể đến các node theo thứ tự khác nhau như minh họa ở Figure 5-12:

![[fig-5-12.png]]
*Figure 5-12: Ghi đồng thời trong một kho dữ liệu kiểu Dynamo: không có thứ tự được định nghĩa rõ ràng.*

**Giải thích từng bước theo Figure 5-12:**
- **Client A** gửi `set X = A` và **Client B** đồng thời gửi `set X = B` tới cụm 3 node (`Node 1, Node 2, Node 3`).
- **`Node 1`** nhận được `X = A` từ Client A, nhưng không bao giờ nhận được `X = B` từ Client B do lỗi mạng/node tạm thời (`node unresponsive`, dấu `X`).
- **`Node 2`** nhận `X = A` từ Client A **trước**, sau đó nhận `X = B` từ Client B **sau**.
- **`Node 3`** nhận `X = B` từ Client B **trước**, sau đó nhận `X = A` từ Client A **sau**.
- Kết quả cuối cùng khi Client B thực hiện `get X`: `Node 1` và `Node 3` trả về **`A`**, còn `Node 2` trả về **`B`**! Nếu mỗi node chỉ đơn giản ghi đè mỗi khi nhận được request, cụm 3 node sẽ rơi vào trạng thái bất nhất quán vĩnh viễn.

---

## 2. Last Write Wins (LWW) — Hội tụ bằng cách vứt bỏ dữ liệu

Một cách đơn giản để ép các replica hội tụ về cùng một giá trị là **Last Write Wins (LWW)**: gắn cho mỗi lệnh ghi một *timestamp*, chọn lệnh ghi có timestamp lớn nhất làm "mới nhất", và vứt bỏ mọi lệnh ghi có timestamp nhỏ hơn. Đây là chiến lược giải quyết xung đột **duy nhất** được hỗ trợ trong **Apache Cassandra** và là tùy chọn trong Riak.

> [!warning] Tại sao LWW cực kỳ nguy hiểm với độ bền dữ liệu (Durability)?
> Trong Figure 5-12, cả Client A và Client B đều không hề hay biết về sự tồn tại của nhau khi gửi lệnh ghi — tức là **không có khái niệm cái nào xảy ra "trước"**; chúng là hai lệnh ghi **concurrent** (thứ tự không xác định). Khi LWW gắn timestamp để ép một thứ tự giả tạo:
> - Dù cả hai lệnh ghi đều đã trả về thành công cho client (vì đã ghi đủ $w$ replicas), **chỉ một lệnh ghi sống sót và lệnh còn lại bị xóa bỏ âm thầm**.
> - Tệ hơn nữa, do hiện tượng lệch đồng hồ (*clock skew*, [[Ch08 - The Trouble with Distributed Systems]]), LWW thậm chí có thể vứt bỏ cả những lệnh ghi **không** đồng thời (xảy ra sau nhưng đồng hồ bị chậm).
>
> **Cách dùng an toàn duy nhất với LWW:** Chỉ ghi mỗi key **đúng một lần duy nhất** rồi coi nó là bất biến (*immutable*) — ví dụ lời khuyên chuẩn khi dùng Cassandra là **dùng UUID làm key** để mỗi thao tác ghi tạo ra một key riêng biệt, tránh hoàn toàn việc cập nhật đè lên cùng một key.

---

## 3. Quan hệ "Happens-Before" & Sự Đồng thời (Concurrency)

Làm thế nào để một thuật toán xác định chính xác hai thao tác $A$ và $B$ là có thứ tự trước-sau hay là đồng thời?
- **Có quan hệ nhân quả (*Happens-before*):** Trong [[03 - Multi-Leader Replication|Figure 5-9]], Client A chèn `x = 1` và Client B tăng `x = x + 1`. Thao tác của B **xây dựng dựa trên** thao tác của A (B biết về A), nên ta nói **A happens before B** ($B$ phụ thuộc nhân quả vào $A$).
- **Đồng thời (*Concurrent*):** Trong Figure 5-12, khi Client A và Client B bắt đầu ghi, cả hai **không hề biết gì về nhau** (không có phụ thuộc nhân quả).

**Định nghĩa chuẩn (Leslie Lamport, 1978):** *Hai thao tác $A$ và $B$ được gọi là **concurrent** nếu không thao tác nào happens-before thao tác kia (tức là cả hai đều không biết về nhau), bất kể thời gian vật lý chúng xảy ra có trùng nhau hay không.* (Trong hệ thống phân tán, ngay cả khi hai thao tác cách nhau vài giây theo đồng hồ vật lý nhưng bị đứt mạng khiến thao tác sau không biết tới thao tác trước, chúng vẫn là **concurrent** — tương tự thuyết tương đối hẹp nơi thông tin không thể truyền nhanh hơn tốc độ ánh sáng).

Tóm lại, với bất kỳ cặp thao tác $A, B$ nào, luôn có đúng 3 khả năng: (1) $A$ happens-before $B$ ($B$ ghi đè $A$); (2) $B$ happens-before $A$ ($A$ ghi đè $B$); hoặc (3) $A$ và $B$ là **concurrent** (tạo ra xung đột cần gộp lại).

---

## 4. Thuật toán theo dõi Happens-Before trên 1 Replica (Ví dụ Giỏ hàng)

Để hiểu thuật toán xác định concurrency không cần dựa vào đồng hồ vật lý, hãy xét trường hợp đơn giản chỉ có **1 replica** với hai client cùng thêm đồ vào một giỏ hàng (hoặc hai kiểm soát viên không lưu cùng thêm máy bay vào một vùng trời) qua 5 bước trong Figure 5-13 và đồ thị phụ thuộc nhân quả tương ứng ở Figure 5-14:

![[fig-5-13.png]]
*Figure 5-13: Ghi nhận các phụ thuộc nhân quả giữa hai client chỉnh sửa đồng thời một giỏ hàng.*

**Giải thích từng bước theo Figure 5-13:**
1. **Bước 1 (`+ milk`):** Client 1 gửi `set key: cart, value: [milk]`. Đây là lần ghi đầu tiên nên server lưu lại, gán `version: 1` và trả về `ok (version: 1, value: [milk])`.
2. **Bước 2 (`+ eggs`):** Client 2 không biết Client 1 vừa thêm sữa, gửi `set key: cart, value: [eggs]` (không kèm version). Server tăng lên `version: 2`, nhận thấy `[eggs]` đồng thời với `[milk]` nên **giữ cả hai giá trị riêng lẻ** và trả về cho Client 2 cả `value: [milk]` lẫn `value: [eggs]` kèm `version: 2`.
3. **Bước 3 (`+ flour`):** Client 1 (vẫn chưa biết về trứng) muốn thêm bột mì nên gửi `value: [milk, flour]` kèm **`version: 1`** (mà server đã cấp cho nó ở bước 1). Nhờ số `version: 1`, server biết `[milk, flour]` kế thừa và thay thế giá trị `version 1` (`[milk]`), nhưng **đồng thời với `version 2` (`[eggs]`)**. Do đó server gán `version: 3`, ghi đè `[milk]`, **giữ lại `[eggs]`** và trả về cả hai cho Client 1.
4. **Bước 4 (`+ ham`):** Client 2 đã nhận cả `[milk]` và `[eggs]` ở bước 2, nên nó tự gộp lại và thêm giăm bông: gửi `value: [eggs, milk, ham]` kèm **`version: 2`**. Server biết `version 2` ghi đè `[eggs]` (và `[milk]` trước đó) nhưng đồng thời với `version 3` (`[milk, flour]`), nên giữ lại `[milk, flour]` (v3) và `[eggs, milk, ham]` (v4).
5. **Bước 5 (`+ bacon`):** Client 1 nhận được `[milk, flour]` và `[eggs]` ở bước 3, gộp lại thêm thịt xông khói: gửi `value: [milk, flour, eggs, bacon]` kèm **`version: 3`**. Server ghi đè `[milk, flour]`, gán `version: 5`, và vẫn giữ `[eggs, milk, ham]` (v4) vì nó đồng thời với v3.


```
Ta thấy trong Đồ thị rằng client nhận và giữ toàn bộ các phiên bản xung đột (sibling versions) mà replica trả về khi đọc, rồi gộp chúng lại ở lượt ghi tiếp theo.)
```

Đồ thị quan hệ nhân quả (*happens-before*) của 5 thao tác trên được biểu diễn trực quan ở Figure 5-14:

![[fig-5-14.png]]
*Figure 5-14: Đồ thị các phụ thuộc nhân quả trong Figure 5-13.*

**Giải thích theo Figure 5-14:**
- Từ trạng thái `empty`, hai nhánh `+ milk` và `+ eggs` tách ra song song (không có mũi tên nối giữa chúng $\rightarrow$ concurrent).
- Mũi tên từ `+ milk` đi tới `+ flour` (`[milk]`) và đi tới `+ ham` (vì Client 2 nhận `[milk]` ở phản hồi bước 2); mũi tên từ `+ eggs` đi tới `+ ham` (`[eggs]`) và `+ bacon`.
- Cuối cùng còn lại hai nhánh song song (**siblings**): `[milk, flour, eggs, bacon]` và `[eggs, milk, ham]`. Dù không client nào có bức tranh toàn vẹn tức thời, **không một thao tác ghi nào bị mất** và các phiên bản cũ đều được dọn dẹp dần.

### Quy tắc tổng quát của thuật toán & Xử lý Siblings
- Server duy trì một *version number* cho mỗi key (tăng dần mỗi lần ghi) và **không cần hiểu nội dung value**. Client bắt buộc phải **đọc trước khi ghi**, gộp tất cả các giá trị nhận được, và gửi kèm *version number* của lần đọc trước đó. Server ghi đè mọi giá trị có version $\le$ version client gửi lên, và giữ lại mọi giá trị có version $>$ (vì chúng là *concurrent*).
- **Merging Siblings & Tombstones:** Trong Riak, các giá trị đồng thời còn lại được gọi là **siblings**. Với giỏ hàng chỉ thêm món, ứng dụng chỉ cần lấy hợp (*union*) hai sibling `[milk, flour, eggs, bacon]` và `[eggs, milk, ham]` thành `[milk, flour, eggs, bacon, ham]` (lọc trùng). **Cảnh báo:** Nếu cho phép **xóa món khỏi giỏ hàng**, phép hợp đơn thuần sẽ làm món đã xóa **"đội mồ sống dậy"** (lỗi kinh điển từng xảy ra ở Amazon)! Để ngăn chặn, khi xóa một phần tử phải để lại một dấu xóa (**tombstone**) kèm version number thích hợp — hoặc dùng **CRDTs** (như trong Riak 2.0) để tự động gộp cả thao tác xóa.

---

## 5. Version Vectors (Mở rộng ra nhiều Replicas không Leader)

Thuật toán dùng một *version number* duy nhất ở Figure 5-13 chỉ hoạt động trên **1 replica**. Khi chuyển sang kiến trúc **leaderless có nhiều replicas** cùng nhận ghi đồng thời, một con số duy nhất không đủ nữa — ta cần duy trì **một version number cho mỗi replica (và cho mỗi key)**.

Mỗi replica tự tăng bộ đếm version của riêng mình khi xử lý một lệnh ghi, đồng thời theo dõi các version number mới nhất mà nó đã thấy từ tất cả các replica khác. Tập hợp tất cả các version number của mọi replica này được gọi là một **Version Vector** (hoặc biến thể cải tiến **Dotted Version Vector** được sử dụng trong **Riak 2.0**, mã hóa thành chuỗi *causal context* gửi qua lại giữa server và client).

- Giống như số version ở Figure 5-13, **version vector** được gửi kèm từ các replica tới client khi đọc, và client phải gửi ngược lại cho database khi ghi tiếp theo.
- Nhờ version vector, database phân biệt chính xác đâu là ghi đè kế thừa và đâu là ghi đồng thời, đồng thời đảm bảo an toàn tuyệt đối khi client **đọc từ một replica này rồi ghi đè lên một replica khác** — có thể sinh ra siblings, nhưng không bao giờ làm mất dữ liệu miễn là siblings được gộp đúng cách.

*(Lưu ý thuật ngữ: Version vector đôi khi bị gọi nhầm là **vector clock**. Thực tế chúng có khác biệt tinh tế — khi so sánh trạng thái giữa các replicas, **version vectors** mới là cấu trúc dữ liệu chính xác).*
