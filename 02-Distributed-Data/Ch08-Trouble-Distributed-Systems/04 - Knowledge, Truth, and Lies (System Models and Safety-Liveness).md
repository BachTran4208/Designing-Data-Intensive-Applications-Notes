---
tags:
  - ddia
  - distributed-systems
  - quorum
  - fencing-tokens
  - byzantine-faults
  - system-model
  - safety-liveness
part: "Part II - Distributed Data"
chapter: "Ch08"
status: complete
aliases:
  - Knowledge, Truth, and Lies
  - Fencing Tokens
  - Byzantine Faults
  - System Models
  - Safety and Liveness
related:
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[02 - Unreliable Networks]]"
  - "[[03 - Unreliable Clocks and Process Pauses]]"
  - "[[04 - Leaderless Replication (Dynamo-Style)]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 04 - Knowledge, Truth, and Lies (System Models and Safety-Liveness)

> [!important] Core Principle (Nguyên lý cốt lõi)
> Trong hệ thống phân tán không có bộ nhớ dùng chung, một node **không thể biết chắc điều gì** — nó chỉ có thể đoán dựa trên thông điệp nhận được (hoặc không nhận được). Vì một node có thể bị lỗi mạng một chiều hoặc ngủ quên do GC pause, **nó không thể tự tin vào phán đoán của chính mình**. Mọi quyết định quan trọng (như tuyên bố ai đó chết, bầu Leader, giữ Lock) phải dựa trên **đa số đồng thuận (Quorum)**, và tài nguyên đích phải tự bảo vệ mình bằng **Fencing Tokens**.

---

## 1. Chân Lý Thuộc Về Đa Số (The Truth Is Defined by the Majority)

Hãy xét hai kịch bản "ác mộng" trong hệ thống phân tán:
1. **Lỗi mạng bất đối xứng (Asymmetric fault):** Một node vẫn nhận được mọi gói tin gửi tới nó và hoạt động hoàn toàn bình thường, nhưng mọi gói tin nó gửi ra ngoài đều bị rớt. Các node khác không nghe thấy hồi âm nên sau timeout liền **tuyên bố nó đã chết** — giống như một người tỉnh táo bị khiêng ra nghĩa địa vừa đi vừa gào *"Tôi chưa chết!"* nhưng không ai nghe thấy.
2. **Ngủ quên do GC pause:** Một node bị kẹt *stop-the-world GC* suốt 1 phút, không trả lời ai. Các node khác chờ mãi liền tuyên bố nó chết và đưa lên xe tang. Đúng lúc đó GC chạy xong, node nọ "bật nắp quan tài" ngồi dậy trò chuyện vui vẻ như chưa từng có chuyện gì xảy ra — trong cảm nhận của nó, chỉ vừa mới chớp mắt!

**Bài học:** Một node đơn lẻ không thể tin tưởng đánh giá chủ quan của chính mình. Hệ thống phân tán dùng **Quorum** (bỏ phiếu giữa các node — phổ biến nhất là **đa số tuyệt đối > 50%** số node, ví dụ cụm 3 node chịu được 1 node chết, cụm 5 node chịu được 2 node chết). Nếu một quorum tuyên bố node A đã chết, node A **buộc phải chấp nhận mình đã chết** và từ chức, bất chấp việc nó cảm thấy mình vẫn hoàn toàn khỏe mạnh. Sở dĩ quorum đa số an toàn vì **không thể tồn tại đồng thời hai phe đa số có quyết định mâu thuẫn nhau** (sẽ phân tích sâu ở [[Ch09 - Consistency and Consensus]]).

---

## 2. Leader, Distributed Lock và Kỹ Thuật Fencing Tokens

Rất nhiều bài toán đòi hỏi chỉ được phép có **duy nhất một** thực thể tại một thời điểm: chỉ 1 Leader cho mỗi partition (tránh *split brain*), chỉ 1 client giữ Lock ghi vào một file, hoặc chỉ 1 người dùng đăng ký được một `username` duy nhất.

Nếu một node từng là "người được chọn" (*the chosen one*) nhưng đã bị đa số phế truất trong lúc nó bị GC pause hoặc đứt mạng, việc nó tỉnh dậy và tiếp tục hành động với ảo tưởng mình vẫn nắm quyền sẽ gây hỏng dữ liệu nghiêm trọng. Figure 8-4 minh họa một lỗi kinh điển từng xảy ra trong thực tế ở **Apache HBase**:

![[fig-8-04.png]]
*Figure 8-4: Triển khai sai distributed lock: Client 1 tin rằng lease của mình vẫn còn hiệu lực dù thực tế đã hết hạn, dẫn đến ghi đè làm hỏng file trong storage.*

**Guided Walkthrough theo Figure 8-4:**
- 4 thực thể theo thời gian (`time`): **Lock service**, **Client 1**, **Client 2**, và **Storage**.
- **Bước 1:** `Client 1` gửi `get lease` tới `Lock service` và nhận `ok` (`lock held by client 1`).
- **Bước 2:** Ngay sau đó, `Client 1` rơi vào trạng thái hộp xám **`stop-the-world GC pause`** kéo dài. Ở phía trên, thời hạn khóa của `Client 1` kết thúc (`lease expired`).
- **Bước 3:** `Client 2` gửi `get lease` tới `Lock service` và nhận `ok` (`lock held by client 2`). `Client 2` tiến hành `write data` xuống `Storage` và nhận `ok`.
- **Bước 4:** `Client 1` thoát khỏi GC pause. Vì không biết thời gian đã trôi qua và lease đã mất, `Client 1` ung dung gửi `write data` xuống `Storage`, đụng độ với dữ liệu của `Client 2` và làm **nổ tung/hỏng dữ liệu** trên `Storage`!

### Giải pháp: Fencing Tokens (Thẻ rào chắn)

Để ngăn một node "hết thời" phá hoại hệ thống, ta áp dụng kỹ thuật **Fencing** như Figure 8-5:

![[fig-8-05.png]]
*Figure 8-5: Đảm bảo an toàn truy cập storage bằng cách chỉ cho phép ghi theo thứ tự tăng dần của fencing token.*

**Guided Walkthrough theo Figure 8-5:**
- Mỗi lần `Lock service` cấp lock/lease, nó trả kèm một **fencing token** là con số **tăng đơn điệu** theo mỗi lần cấp.
- **Bước 1:** `Client 1` gọi `get lease`, `Lock service` trả `ok, token: 33`. `Client 1` rơi vào `stop-the-world GC pause`, rồi `lease expired`.
- **Bước 2:** `Client 2` gọi `get lease`, `Lock service` trả `ok, token: 34`. `Client 2` gửi `write token: 34` xuống `Storage`. `Storage` ghi nhận token lớn nhất đã xử lý là `34` và trả `ok`.
- **Bước 3:** `Client 1` tỉnh dậy sau GC pause, gửi `write token: 33` xuống `Storage`. `Storage` đối chiếu thấy `33 < 34` nên lập tức **từ chối (`rejected: old token`)**, bảo vệ dữ liệu nguyên vẹn!

> [!important] Trách nhiệm thuộc về Server lưu trữ
> Cơ chế này đòi hỏi **chính tài nguyên đích (Storage) phải chủ động kiểm tra token**, không được tin vào việc client tự kiểm tra trạng thái lock của chính mình (vì client có thể là phần mềm do nhóm khác viết với ưu tiên khác, hoặc bị lag/pause). Trong thực tế:
> - Nếu dùng **Apache ZooKeeper** làm lock service, có thể lấy **`zxid`** (transaction ID) hoặc **`cversion`** (node version) làm fencing token vì chúng tăng đơn điệu tuyệt đối.
> - Nếu storage không hỗ trợ kiểm tra token sẵn, có thể lách bằng cách **nhúng fencing token vào ngay tên file** khi ghi.

---

## 3. Lỗi Byzantine (Byzantine Faults) & Khi Nào Cần Bận Tâm

Fencing token chỉ chặn được một node **vô tình** hành động sai (như chưa kịp biết lease hết hạn). Nếu một node cố tình **nói dối** (giả mạo token `999`), fencing token sẽ vô hiệu.

- **Byzantine Fault:** Là lỗi khi một node không chỉ chậm hay sập, mà còn có thể **"nói dối"** — gửi thông điệp sai lệch, giả mạo, mâu thuẫn để đánh lừa các node khác. Bài toán đạt đồng thuận trong môi trường không tin cậy này gọi là **Byzantine Generals Problem** (tổng quát hóa từ *Two Generals Problem*, do Leslie Lamport đặt tên theo nghĩa "quan liêu, rắc rối, mưu mô" của đế chế Byzantine để tránh xúc phạm độc giả hiện đại thay vì gọi là *Albanian Generals Problem*).
- **Khi nào cần Byzantine Fault Tolerance (BFT)?**
  1. **Môi trường hàng không vũ trụ (như SpaceX, máy bay):** Bức xạ vũ trụ có thể làm hỏng bit trong RAM hoặc thanh ghi CPU, khiến máy tính gửi dữ liệu sai lệch ngẫu nhiên với hậu quả chết người.
  2. **Mạng lưới đa tổ chức không tin cậy lẫn nhau:** Ví dụ mạng P2P như **Bitcoin / Blockchain**, nơi các bên tham gia có động cơ gian lận và không có cơ quan trung ương nào phân xử.
- **Tại sao hệ thống datacenter thông thường bỏ qua BFT?**
  - Trong datacenter của một tổ chức, các node đều do bạn kiểm soát, bức xạ thấp, nên giả định hợp lý là **nodes are unreliable but honest** (không đáng tin về tốc độ/sống chết, nhưng không nói dối).
  - Giao thức BFT cực kỳ phức tạp, tốn kém, thường đòi hỏi **siêu đa số > 2/3 số node** hoạt động đúng (ví dụ 4 node chỉ chịu được tối đa 1 node lỗi). Hơn nữa, nếu bạn deploy **cùng một bản phần mềm** lên mọi node thì BFT cũng **không cứu được bug phần mềm hay lỗ hổng bảo mật** (muốn chống bug bằng BFT phải viết 4 bản cài đặt độc lập!). Bảo mật trước hacker vẫn dựa vào authentication, access control, encryption và firewall.

**Phòng thủ thực dụng trước "nói dối nhẹ" (Weak forms of lying):** Dù không dùng BFT đầy đủ, vẫn nên thêm các lớp kiểm tra rẻ tiền chống hỏng bit/cấu hình sai:
- **Checksum ở tầng ứng dụng:** Vì checksum có sẵn của TCP/UDP đôi khi vẫn để lọt gói tin hỏng do lỗi phần cứng/driver.
- **Input sanitization & sanity-checking:** Kiểm tra biên giá trị, giới hạn kích thước chuỗi ở API công khai (chống DoS tràn bộ nhớ) và kiểm tra cơ bản ở parser nội bộ.
- **Dùng nhiều NTP server:** Client NTP hỏi nhiều server cùng lúc để phát hiện và loại bỏ server cấu hình sai như giá trị ngoại lai.

---

## 4. Mô Hình Hệ Thống (System Models) & Tính Đúng Đắn

Để chứng minh thuật toán phân tán chạy đúng mà không phụ thuộc chi tiết phần cứng cụ thể, khoa học máy tính định nghĩa **System Model** dựa trên hai trục:

### 4.1 Giả định về Thời gian (Timing Assumptions)
1. **Synchronous model:** Độ trễ mạng, thời gian pause của tiến trình và sai số đồng hồ đều **có cận trên cố định (bounded)**. Không thực tế cho đa số hệ thống mạng gói tin.
2. **Partially synchronous model (Thực tế nhất):** Hệ thống hành xử như *synchronous* **phần lớn thời gian**, nhưng thỉnh thoảng có thể vượt ngưỡng — khi đó độ trễ mạng, pause và sai số đồng hồ có thể phình to tùy ý.
3. **Asynchronous model:** Thuật toán **không được giả định bất kỳ điều gì về thời gian** — thậm chí không có đồng hồ nên không dùng được timeout. Rất hạn chế số bài toán giải được.

### 4.2 Giả định về Lỗi Node (Node Failure Models)
1. **Crash-stop faults:** Node chỉ có thể lỗi theo một cách là crash đột ngột và **biến mất vĩnh viễn** không bao giờ quay lại.
2. **Crash-recovery faults (Thực tế nhất):** Node có thể crash bất cứ lúc nào và **tỉnh lại sau một khoảng thời gian bất định**. Dữ liệu trên RAM mất sạch, nhưng dữ liệu trên **stable storage (đĩa cứng)** được giả định là còn nguyên vẹn.
3. **Byzantine (arbitrary) faults:** Node có thể làm bất cứ điều gì, kể cả lừa dối các node khác.

=> **Mô hình hữu ích nhất cho hệ thống thực tế:** **Partially synchronous model + Crash-recovery faults**.

### 4.3 Safety vs. Liveness Properties

Để định nghĩa một thuật toán là "đúng", ta liệt kê các thuộc tính (*properties*) của nó. Ví dụ với thuật toán sinh **fencing token**:
- *Uniqueness:* Không bao giờ cấp trùng cùng một token cho hai request.
- *Monotonic sequence:* Nếu request $x$ xong trước khi request $y$ bắt đầu, thì $t_x < t_y$.
- *Availability:* Một node không bị crash gửi yêu cầu thì **cuối cùng (eventually)** sẽ nhận được phản hồi.

Các thuộc tính này chia làm 2 loại với bản chất toán học khác nhau:
- **Safety ("Nothing bad happens"):** *Uniqueness* và *Monotonic sequence* là **safety properties**. Nếu safety bị vi phạm, ta có thể chỉ ra **một thời điểm cụ thể** lúc nó bị phá vỡ — và một khi đã hỏng thì **không thể hoàn tác** (*cannot be undone*). Trong thuật toán phân tán, **Safety luôn phải được đảm bảo tuyệt đối trong mọi tình huống** (kể cả khi mọi node crash hay mạng đứt hoàn toàn, thuật toán thà đứng im chứ không được trả kết quả sai).
- **Liveness ("Something good eventually happens"):** *Availability* (và *Eventual consistency*) là **liveness properties** — dấu hiệu nhận biết là thường có chữ **"eventually"**. Tại một thời điểm cụ thể nó có thể chưa thỏa mãn (chưa nhận được phản hồi), nhưng vẫn còn hy vọng nó sẽ thỏa mãn trong tương lai. Liveness **được phép kèm điều kiện (caveats)**: ví dụ chỉ cần trả lời nếu đa số node còn sống và mạng cuối cùng hồi phục sau thời gian gián đoạn hữu hạn.

### 4.4 Khoảng cách giữa Mô hình Lý thuyết và Thực tế
Mô hình hệ thống luôn là sự đơn giản hóa thực tế. Ví dụ, mô hình *crash-recovery* giả định đĩa cứng không bao giờ mất dữ liệu — nhưng thực tế ổ đĩa có thể hỏng bit, bị xóa nhầm, hoặc lỗi firmware khiến server reboot xong không nhận diện được ổ cứng (làm node quorum bị **"mất trí nhớ" — amnesia**, phá vỡ điều kiện quorum!).

Khi tình huống "bất khả thi" theo giả thuyết xảy ra ngoài đời thực, phần mềm đôi khi chỉ còn cách in ra `printf("Sucks to be you"); exit(666);` và nhờ kỹ sư vận hành dọn dẹp. Tuy nhiên, phân tích lý thuyết trên *system model* vẫn vô giá vì nó giúp phát hiện sớm các lỗ hổng tinh vi trong thuật toán trước khi chúng bộc lộ ở môi trường production — nơi lý thuyết và kiểm thử thực nghiệm luôn phải song hành.

---

## 5. Liên kết mở rộng
- Tiếp theo: [[Ch09 - Consistency and Consensus]] — Các thuật toán giải quyết bài toán đồng thuận trong mô hình hệ thống khắc nghiệt này.
- Tổng quan chương: [[Ch08 - The Trouble with Distributed Systems]]
