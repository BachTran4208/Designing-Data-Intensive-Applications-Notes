---
tags:
  - ddia
  - distributed-data
  - causality
  - causal-consistency
  - lamport-timestamps
  - ordering
part: "Part II - Distributed Data"
chapter: "Ch09"
status: complete
aliases:
  - Causal Consistency
  - Partial Order vs Total Order
  - Lamport Timestamps
  - Sequence Number Ordering
related:
  - "[[Ch09 - Consistency and Consensus]]"
  - "[[01 - Linearizability (Tính tuyến tính hóa)]]"
  - "[[02 - Relying on, Implementing, and the Cost of Linearizability]]"
  - "[[04 - Total Order Broadcast and Distributed Transactions (2PC)]]"
  - "[[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]"
---

# 03 - Ordering Guarantees, Causality, and Lamport Timestamps

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Tính nhân quả (Causality)** áp đặt một **thứ tự bộ phận (partial order)** lên các sự kiện: nguyên nhân phải xảy ra trước kết quả, còn các sự kiện đồng thời (*concurrent*) thì không thể so sánh thứ tự. **Causal Consistency** là mô hình nhất quán mạnh nhất không bị chậm đi bởi độ trễ mạng và vẫn khả dụng khi mạng chia cắt. Để biểu diễn thứ tự nhân quả một cách gọn nhẹ, ta dùng **Lamport Timestamps** — tuy nhiên, chỉ có thứ tự toàn phần thôi là **chưa đủ** cho các ràng buộc thời gian thực như kiểm tra username duy nhất, vì ta còn cần biết *khi nào thứ tự đó đã chốt xong*.

---

## 1. Tại sao Thứ tự (Ordering) và Tính nhân quả (Causality) lại quan trọng?

Xuyên suốt cuốn sách, chủ đề **thứ tự (ordering)** lặp đi lặp lại ở mọi nơi:
- **[[Ch05 - Replication]]:** Leader quyết định thứ tự các lệnh ghi trong replication log để followers áp dụng giống hệt nhau.
- **[[Ch07 - Transactions]]:** Serializability đảm bảo các transaction chạy như thể theo một thứ tự tuần tự.
- **[[Ch08 - The Trouble with Distributed Systems]]:** Dùng đồng hồ và timestamp để cố gắng sắp xếp thứ tự sự kiện.

Một lý do cốt lõi khiến thứ tự quan trọng là để **bảo toàn tính nhân quả (causality)**. Ta đã gặp rất nhiều lỗi vi phạm nhân quả:
1. **Consistent prefix reads (Figure 5-5):** Người xem thấy câu trả lời xuất hiện trước câu hỏi.
2. **Multi-leader replication (Figure 5-9):** Lệnh `UPDATE` một dòng vượt mặt lệnh `INSERT` dòng đó do trễ mạng.
3. **Happens-before (Figure 5-14):** Nếu A *happens-before* B thì B có thể biết hoặc phụ thuộc vào A; nếu đồng thời thì không có liên kết nhân quả.
4. **Snapshot Isolation (Figure 7-6):** Một *consistent snapshot* phải nhất quán với nhân quả (có câu trả lời thì phải có câu hỏi); *read skew* là đọc trạng thái vi phạm nhân quả.
5. **Write Skew & SSI (Figure 7-8):** Hành động nghỉ trực phụ thuộc nhân quả vào kết quả quan sát xem ai đang trực; SSI theo dõi phụ thuộc nhân quả để phát hiện write skew.
6. **Alice & Bob (Figure 9-1) và Image Resizer (Figure 9-5):** Tin nhắn báo hoặc tiếng reo của Alice phụ thuộc nhân quả vào dữ liệu đã ghi trước đó.

Nếu một hệ thống tuân thủ đúng thứ tự áp đặt bởi nhân quả, ta gọi nó là **causally consistent** (nhất quán nhân quả).

---

## 2. Partial Order vs. Total Order & Vị thế của Causal Consistency

- **Total Order (Thứ tự toàn phần):** Bất kỳ hai phần tử nào cũng so sánh được lớn hơn/nhỏ hơn (như tập số tự nhiên: `5 < 13`).
  - **Linearizability** tạo ra một **total order**: mọi thao tác nằm trên một dòng thời gian thẳng duy nhất (không có thao tác đồng thời theo nghĩa rẽ nhánh).
- **Partial Order (Thứ tự bộ phận):** Có những cặp phần tử so sánh được (khi cái này chứa cái kia), nhưng có những cặp **không thể so sánh (incomparable)** (ví dụ tập hợp `{a, b}` và `{b, c}`).
  - **Causality** định nghĩa một **partial order**: hai sự kiện có liên hệ nhân quả (*happens-before*) thì có thứ tự, còn hai sự kiện đồng thời (*concurrent*) thì không thể so sánh — giống như đồ thị lịch sử commit của **Git** có rẽ nhánh (*branch*) và gộp nhánh (*merge*).

### Mối quan hệ giữa Linearizability và Causal Consistency
- **Linearizability $\implies$ Causal Consistency:** Mọi hệ thống linearizable đều tự động bảo toàn tính nhân quả (kể cả khi có nhiều kênh giao tiếp như Figure 9-5) mà không cần truyền thêm metadata.
- **Điểm cân bằng vàng:** Linearizability rất đắt đỏ về độ trễ và availability. May mắn là nhiều bài toán thực tế **chỉ cần Causal Consistency** là đủ. Thực tế đã chứng minh: **Causal Consistency là mô hình nhất quán mạnh nhất không bị chậm lại bởi độ trễ mạng và vẫn giữ được availability khi mạng chia cắt** (định lý CAP không áp dụng cho causal consistency).

Để duy trì causal consistency trong hệ thống không linearizable, replica phải đảm bảo mọi thao tác tiền đề nhân quả đã được xử lý trước khi áp dụng thao tác đến sau — bằng cách tổng quát hóa **Version Vectors** ([[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]) ra toàn bộ database và truyền kèm phiên bản dữ liệu đã đọc khi ghi.

---

## 3. Sequence Number Ordering & Lamport Timestamps

Việc theo dõi tường minh mọi dữ liệu đã đọc để suy ra phụ thuộc nhân quả thường quá tốn kém. Thay vào đó, ta có thể gắn **sequence number** (từ một **logical clock** — bộ đếm logic, không dùng đồng hồ vật lý) để tạo ra một **total order nhất quán với nhân quả** (nếu A *happens-before* B thì `seq(A) < seq(B)`; nếu đồng thời thì thứ tự tùy ý).

- Trong **Single-leader replication**, Leader chỉ việc tăng dần một bộ đếm cho mỗi lệnh ghi trong replication log $\rightarrow$ log tự nhiên vừa là total order, vừa nhất quán với nhân quả.

### 3.1 Ba cách sinh Sequence Number không có Leader (và đều HỎNG về nhân quả)
Khi không có single leader (multi-leader, leaderless, hoặc partitioned DB), các cách thông thường sau đều tạo số duy nhất nhưng **vi phạm nhân quả**:
1. **Mỗi node tự sinh tập số riêng** (node chẵn / node lẻ, hoặc nhúng Node ID vào bit thấp): Node xử lý nhiều request hơn sẽ có bộ đếm chạy nhanh hơn $\rightarrow$ không biết thao tác số chẵn hay số lẻ xảy ra trước về mặt nhân quả.
2. **Dùng Physical Clock Timestamp (như LWW):** Dính lỗi *clock skew* (Figure 8-3), thao tác xảy ra sau về mặt nhân quả có thể bị gắn timestamp nhỏ hơn. *(Ngoại lệ hiếm hoi là Google Spanner chờ hết khoảng bất định của đồng hồ).*
3. **Cấp phát trước các block số (Block allocator):** Node A lấy block `1–1,000`, Node B lấy block `1,001–2,000` $\rightarrow$ thao tác sinh ra sau ở Node A (ví dụ số `50`) vẫn nhỏ hơn thao tác cũ ở Node B (`1,050`).

### 3.2 Lamport Timestamps (Figure 9-8)
Đề xuất năm 1978 bởi Leslie Lamport, **Lamport timestamp** là một cặp `(counter, node ID)`. Trong đó, `counter` tạo thứ tự và `node ID` phá vỡ thế hòa khi hai node có cùng `counter` (đảm bảo mọi timestamp là duy nhất và có **total order**: cặp nào có `counter` lớn hơn thì lớn hơn; nếu `counter` bằng nhau thì so `node ID`).

Điểm mấu chốt giúp Lamport timestamp **nhất quán với nhân quả**: mọi node và mọi client đều lưu lại giá trị **`max` counter** lớn nhất từng thấy và gửi kèm trong mọi request/response; khi một node nhận được `max` lớn hơn `counter` hiện tại của mình, nó lập tức nhảy `counter` lên bằng `max` đó rồi mới tăng thêm 1 cho thao tác mới.

![[fig-9-08.png]]
*Figure 9-8: Lamport timestamps cung cấp một thứ tự toàn phần nhất quán với tính nhân quả.*

**Guided Walkthrough (Figure 9-8):**
1. Ban đầu **Client A** và **Client B** đều có `max = 0`.
2. **Client A** gửi `write` tới **Node 1**: Node 1 tăng `c = 1`, trả về `(1, 1)` $\rightarrow$ Client A cập nhật `max = 1`.
3. Song song đó, **Client B** gửi liên tiếp 4 lệnh `write` tới **Node 2** (`max` của B tăng dần `0 -> 1 -> 2 -> 3`, còn Node 2 tăng `c = 1 -> 2 -> 3 -> 4` và trả về `(1, 2)`, `(2, 2)`, `(3, 2)`, `(4, 2)`).
4. **Client A** gửi một lệnh `write` (`max = 1`) tới **Node 2**: Node 2 tăng từ `c = 4` lên `c = 5`, trả về `(5, 2)` $\rightarrow$ Client A cập nhật `max = 5`.
5. Tiếp theo, **Client A** gửi lệnh `write` (`max = 5`) tới **Node 1**: lúc này `c` của Node 1 mới là `1`, nhưng vì nhận được `max = 5 > 1`, Node 1 **nhảy cóc `c` lên `5` rồi tăng thành `c = 6`** và trả về `(6, 1)`.
6. Ngay sau đó **Client B** gửi `write` (`max = 4`) tới **Node 2**: Node 2 đã ở `c = 5` nên tăng lên `c = 6` và trả về `(6, 2)`. Hai cặp `(6, 1)` và `(6, 2)` có cùng `counter = 6` nhưng phân biệt rõ nhờ `node ID` (`(6, 2) > (6, 1)`).

> [!warning] Lamport Timestamps vs. Version Vectors
> - **Version Vectors** phân biệt được hai thao tác là *đồng thời (concurrent)* hay *phụ thuộc nhân quả (causally dependent)*.
> - **Lamport Timestamps** luôn ép thành một **total order**, nên từ Lamport timestamp bạn **không thể biết** hai thao tác là đồng thời hay phụ thuộc nhân quả. Đổi lại, Lamport timestamp cực kỳ gọn nhẹ (chỉ gồm 1 cặp số).

---

## 4. Tại sao Timestamp Ordering vẫn CHƯA ĐỦ?

Dù Lamport timestamps cho ta một thứ tự toàn phần nhất quán với nhân quả, nó **không đủ** để giải quyết các bài toán như **đảm bảo username là duy nhất**.

Giả sử hai người dùng đồng thời đăng ký cùng một username trên hai node khác nhau. Nếu dùng Lamport timestamp, sau khi thu thập đủ mọi thao tác trong hệ thống ta dễ dàng chọn người có timestamp nhỏ hơn làm người thắng. **Nhưng ngay tại thời điểm nhận request**, node hiện tại phải trả lời ngay lập tức cho người dùng là thành công hay thất bại — nó **không hề biết** liệu ở một node khác có ai đó đang đồng thời đăng ký đúng username đó với một timestamp nhỏ hơn hay không!

Để chắc chắn không có node nào khác chen vào trước mình trong thứ tự toàn phần, node hiện tại phải đi hỏi tất cả các node khác — và nếu một node chết hoặc mất mạng, cả hệ thống sẽ tê liệt. Nói cách khác: **biết thứ tự toàn phần thôi là chưa đủ; ta cần biết khi nào thứ tự đó đã được chốt (finalized)**. Đó chính là bài toán của **Total Order Broadcast** ở note tiếp theo.

---

## 5. Liên kết mở rộng
- Tiếp theo: [[04 - Total Order Broadcast and Distributed Transactions (2PC)]] — Cách chốt thứ tự toàn phần (*Total Order Broadcast*), sự tương đương với *Linearizable Storage* và *Consensus*, cùng giao thức *Two-Phase Commit (2PC)*.
- Liên quan: [[01 - Linearizability (Tính tuyến tính hóa)]], [[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]].
