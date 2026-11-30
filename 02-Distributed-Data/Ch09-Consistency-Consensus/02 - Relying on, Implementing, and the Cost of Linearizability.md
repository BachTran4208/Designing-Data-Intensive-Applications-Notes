---
tags:
  - ddia
  - distributed-data
  - linearizability
  - cap-theorem
  - quorums
part: "Part II - Distributed Data"
chapter: "Ch09"
status: complete
aliases:
  - CAP Theorem
  - Linearizability Cost
  - Linearizable Quorums
  - Cross-Channel Timing Dependencies
related:
  - "[[Ch09 - Consistency and Consensus]]"
  - "[[01 - Linearizability (Tính tuyến tính hóa)]]"
  - "[[03 - Ordering Guarantees, Causality, and Lamport Timestamps]]"
  - "[[04 - Leaderless Replication (Dynamo-Style)]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
---

# 02 - Relying on, Implementing, and the Cost of Linearizability

> [!important] Core Principle (Nguyên lý cốt lõi)
> Linearizability không chỉ là khái niệm lý thuyết: nó là nền tảng bắt buộc cho **distributed locks / leader election**, **hard uniqueness constraints**, và **tránh race condition qua nhiều kênh giao tiếp**. Tuy nhiên, việc đạt được linearizability đánh đổi trực tiếp với **availability khi đứt mạng (định lý CAP)** và **độ trễ ngay cả khi mạng bình thường** (do giới hạn vật lý của độ trễ mạng biến thiên).

---

## 1. Khi nào hệ thống thực sự cần Linearizability?

Xem tỷ số bóng đá trễ vài giây như ở Figure 9-1 không gây hại nhiều, nhưng có 3 nhóm bài toán thực tế mà việc thiếu linearizability sẽ phá vỡ tính đúng đắn của hệ thống:

### 1.1 Locking và Leader Election
- Trong hệ thống single-leader replication, mọi node phải đồng thuận về một Leader duy nhất để tránh **split brain**. Một cách bầu leader là dùng **lock**: khi khởi động, các node đua nhau chiếm lock; node nào chiếm được sẽ làm Leader. Lock này **bắt buộc phải linearizable** để mọi node đều thấy cùng một chủ sở hữu.
- Các dịch vụ điều phối như **Apache ZooKeeper** và **etcd** dùng thuật toán đồng thuận (consensus) để cung cấp thao tác linearizable cho distributed locks và leader election (thư viện **Apache Curator** cung cấp các recipe bậc cao trên ZooKeeper). *(Lưu ý: mặc định ZooKeeper và etcd đảm bảo linearizable writes, còn reads có thể đọc từ bản sao cũ trừ khi bật `etcd` quorum read hoặc gọi `sync()` trong ZooKeeper).*
- Ở mức hạt mịn hơn, **Oracle Real Application Clusters (RAC)** dùng linearizable lock trên từng *disk page* khi nhiều node dùng chung một hệ thống đĩa lưu trữ (thường đòi hỏi mạng interconnect chuyên dụng).

### 1.2 Constraints và Uniqueness Guarantees (Ràng buộc duy nhất)
- Các ràng buộc cứng (*hard uniqueness constraints*) tại thời điểm ghi — như username/email không trùng lặp, không có 2 file cùng đường dẫn, số dư tài khoản không âm, không bán vượt tồn kho, không đặt trùng ghế máy bay/rạp hát — đều cần **một giá trị mới nhất duy nhất** mà mọi node đồng thuận (tương đương thao tác atomic `cas` gán username nếu giá trị cũ là `null`).
- *(Ngoại lệ: nếu nghiệp vụ cho phép xử lý lỏng lẻo, ví dụ overbook vé máy bay rồi đền bù chuyển chuyến sau, hoặc các ràng buộc foreign key / attribute constraints, thì không nhất thiết cần linearizability).*

### 1.3 Cross-Channel Timing Dependencies (Phụ thuộc thời gian đa kênh)
Trong ví dụ World Cup (Figure 9-1), Bob chỉ phát hiện dữ liệu bị cũ vì có **kênh giao tiếp thứ hai**: giọng nói của Alice truyền tới tai Bob. Tình huống tương tự xảy ra rất phổ biến trong kiến trúc hệ thống phần mềm (Figure 9-5):

![[fig-9-05.png]]
*Figure 9-5: Web server và Image resizer giao tiếp qua cả File storage lẫn Message queue, mở ra nguy cơ race condition.*

**Guided Walkthrough (Figure 9-5):**
1. Người dùng gửi `1. upload image` tới **Web server**.
2. **Web server** thực hiện `2. store full-size image` vào **File storage**.
3. Sau khi ghi xong, Web server gửi `3. send message` vào **Message queue** (vì message broker chỉ hợp cho tin nhắn nhỏ, không nhét cả ảnh vài MB vào queue).
4. **Message queue** thực hiện `4. deliver message` tới **Image resizer**.
5. **Image resizer** gọi `5. fetch full-size image` từ **File storage** để tạo thumbnail rồi `6. store resized image`.

**Nguy cơ:** Nếu **File storage** không linearizable, tốc độ truyền tin qua **Message queue** (bước 3–4) có thể **nhanh hơn** tốc độ sao chép nội bộ bên trong File storage. Khi đó, ở bước 5, Image resizer có thể đọc trúng phiên bản ảnh cũ hoặc không thấy file nào, dẫn đến ảnh gốc và ảnh resize bị **sai lệch vĩnh viễn**. Nếu File storage có tính linearizable, race condition này tự động biến mất.

---

## 2. Khả năng cung cấp Linearizability của các mô hình Replication

Dùng một bản sao duy nhất không chịu lỗi được (mất node là mất/tê liệt dữ liệu), nên ta phải dùng replication ([[Ch05 - Replication]]). Bốn hướng tiếp cận chính cho kết quả rất khác nhau:

1. **Single-leader replication (Có khả năng linearizable — *potentially linearizable*):**
   - Nếu đọc từ Leader hoặc từ các Follower đồng bộ (*synchronously updated followers*), hệ thống có tiềm năng đạt linearizability.
   - **Cạm bẫy:** Không phải mọi single-leader DB đều linearizable (ví dụ dùng snapshot isolation, hoặc có concurrency bugs như MongoDB từng gặp). Ngoài ra, nếu có *split brain* (node tưởng mình là leader nhưng đã bị phế truất) hoặc dùng asynchronous replication làm mất lệnh ghi đã commit khi failover, linearizability bị phá vỡ.
2. **Consensus algorithms (Linearizable):**
   - Các thuật toán đồng thuận giống single-leader ở chỗ có leader, nhưng tích hợp sẵn cơ chế chống split brain và ngăn đọc từ bản sao cũ. Đây là cách **ZooKeeper** và **etcd** triển khai lưu trữ linearizable an toàn.
3. **Multi-leader replication (Không linearizable):**
   - Xử lý ghi đồng thời trên nhiều node và sao chép bất đồng bộ nên tất yếu sinh ra xung đột ghi (*write conflicts*) — bằng chứng rõ ràng của việc không có một bản sao duy nhất.
4. **Leaderless replication / Dynamo-style (Gần như chắc chắn không linearizable):**
   - Nhiều người lầm tưởng cấu hình quorum nghiêm ngặt $w + r > n$ là đủ để có "strong consistency". Thực tế:
     - Cơ chế **Last Write Wins (LWW)** dựa trên đồng hồ vật lý (như **Cassandra**) chắc chắn không linearizable vì *clock skew*.
     - **Sloppy quorums** cũng phá hủy linearizability.
     - Ngay cả với **strict quorums**, độ trễ mạng biến thiên vẫn gây ra vi phạm linearizability như minh họa ở **Figure 9-6**.

![[fig-9-06.png]]
*Figure 9-6: Một kịch bản thực thi không có tính linearizable, mặc dù đã sử dụng strict quorum ($w + r > n$).*

**Guided Walkthrough (Figure 9-6):**
- Giá trị ban đầu `x = 0`, cụm có 3 bản sao (`Replica 1`, `Replica 2`, `Replica 3`), cấu hình $n = 3, w = 3, r = 2$ (thỏa mãn $w + r > n$).
- **Writer** thực hiện `set x = 1` gửi tới cả 3 replica: gói tin tới **Replica 3** đến sớm và trả `ok`, trong khi gói tin tới **Replica 1** và **Replica 2** bị trễ mạng lâu hơn.
- Trong lúc Writer đang chạy, **Reader A** gửi `get x` tới quorum 2 node (Replica 2 và Replica 3): nhận được `1` từ Replica 3 và `0` từ Replica 2 $\rightarrow$ Reader A chọn giá trị mới hơn là `1`.
- **Sau khi Reader A hoàn tất**, **Reader B** gửi `get x` tới một quorum 2 node khác (Replica 1 và Replica 2 — lúc này chưa nhận được lệnh ghi từ Writer): cả hai đều trả về `0`, nên Reader B nhận `0`.
- **Kết luận:** Dù thỏa mãn $w + r > n$, yêu cầu của Reader B bắt đầu *sau khi* Reader A kết thúc nhưng lại trả về giá trị cũ (`0` vs `1`) $\rightarrow$ **vi phạm linearizability**.

> [!note] Có thể sửa Quorum thành Linearizable không?
> Về lý thuyết là **có**, nhưng đánh đổi hiệu năng rất nặng: reader phải chạy **synchronous read repair** trước khi trả kết quả về cho ứng dụng, và writer phải đọc trạng thái mới nhất từ một quorum trước khi ghi. **Riak** không làm synchronous read repair vì quá chậm; **Cassandra** có chờ read repair khi đọc quorum, nhưng vẫn mất linearizability khi có ghi đồng thời do dùng LWW. Hơn nữa, cách này chỉ làm được `read`/`write`, **không** làm được atomic `cas` (vì `cas` đòi hỏi thuật toán consensus). Do đó, an toàn nhất là coi hệ thống Dynamo-style **không linearizable**.

---

## 3. Cái giá của Linearizability (The Cost of Linearizability)

### 3.1 Định lý CAP và sự đánh đổi khi đứt mạng (Figure 9-7)
Xét kiến trúc multi-datacenter trong **Figure 9-7**:

![[fig-9-07.png]]
*Figure 9-7: Sự cố gián đoạn mạng buộc phải lựa chọn giữa tính linearizability và tính sẵn sàng (availability).*

**Guided Walkthrough (Figure 9-7):**
- Có 2 trung tâm dữ liệu (**Datacenter 1** và **Datacenter 2**), mỗi nơi có **Application** phục vụ **Clients** và một **DB** nối với nhau qua **Replication connection**.
- Khi xảy ra **Network interruption (Network partition)** cắt đứt đường nối giữa 2 datacenter (mỗi bên vẫn hoạt động nội bộ bình thường):
  - Với **multi-leader**: cả hai datacenter tiếp tục nhận ghi bình thường và xếp hàng đợi đồng bộ lại khi mạng thông $\rightarrow$ **Available**, nhưng **không linearizable**.
  - Với **single-leader** (giả sử Leader nằm ở Datacenter 1): mọi lệnh ghi và mọi lệnh đọc linearizable từ Datacenter 2 phải đi qua mạng tới Datacenter 1. Khi đứt mạng, clients ở Datacenter 2 không thể liên lạc với Leader $\rightarrow$ không thể ghi hay đọc linearizable $\rightarrow$ **mất khả năng phục vụ (Unavailable)** cho tới khi mạng được sửa.

Đây chính là bản chất của **Định lý CAP (CAP Theorem)** do Eric Brewer đề xuất năm 2000 (dù các nhà thiết kế DB phân tán đã biết từ thập niên 1970):
- Nếu ứng dụng đòi hỏi **Linearizability (C)** và xảy ra **Network Partition (P)**, các replica bị cô lập buộc phải chờ hoặc trả lỗi $\rightarrow$ mất **Availability (A)**.
- Nếu không cần linearizability, mỗi replica có thể xử lý độc lập khi bị cô lập $\rightarrow$ giữ được **Availability**.

> [!warning] Định lý CAP thường bị hiểu sai ("The Unhelpful CAP Theorem")
> - Khẩu hiệu phổ biến *"Consistency, Availability, Partition tolerance: pick 2 out of 3"* là **sai lệch**, vì **network partition là một lỗi vật lý tất yếu xảy ra**, bạn không thể chọn "không có P". Cách phát biểu đúng phải là: **"Either Consistent or Available when Partitioned"** (Chọn Nhất quán hay Sẵn sàng *khi* bị chia cắt mạng).
> - Phân loại database thành **CP** hay **AP** cũng có nhiều lỗ hổng vì định nghĩa "Availability" trong chứng minh hình thức của CAP rất hẹp và khác với nghĩa thông thường; CAP cũng chỉ xét đúng một mô hình nhất quán (linearizability) và đúng một loại lỗi (network partition), bỏ qua độ trễ mạng hay node chết. Vì vậy, ngày nay CAP chủ yếu mang giá trị lịch sử và nên tránh lạm dụng khi thiết kế hệ thống.

### 3.2 Linearizability và Độ trễ mạng (Ngay cả khi không có lỗi!)
Điều ít người nhận ra là **ngay cả RAM trên CPU đa nhân hiện đại cũng không linearizable**: mỗi nhân CPU có bộ nhớ đệm (cache) và *store buffer* riêng; thao tác ghi vào cache được đẩy xuống RAM chính một cách bất đồng bộ (trừ khi dùng lệnh *memory barrier / fence*). Lý do CPU từ bỏ linearizability hoàn toàn không phải vì định lý CAP hay lỗi mạng, mà vì **hiệu năng (performance)**.

Tương tự trong hệ thống phân tán: **Linearizability luôn chậm**, không chỉ lúc đứt mạng. Định lý của **Attiya và Welch** chứng minh rằng để đảm bảo linearizability, **thời gian phản hồi của lệnh đọc/ghi tối thiểu phải tỷ lệ thuận với độ bất định của độ trễ mạng** (*uncertainty of delays in the network*). Trên các mạng máy tính thực tế có độ trễ dao động mạnh ([[Ch08 - The Trouble with Distributed Systems]]), thuật toán linearizable bắt buộc phải chậm; **không tồn tại thuật toán nào nhanh hơn**.

---

## 4. Liên kết mở rộng
- Tiếp theo: [[03 - Ordering Guarantees, Causality, and Lamport Timestamps]] — Mô hình nhất quán nhân quả (*Causal Consistency*) như điểm cân bằng vàng không bị định lý CAP trói buộc.
- Liên quan: [[01 - Linearizability (Tính tuyến tính hóa)]], [[04 - Leaderless Replication (Dynamo-Style)]], [[Ch08 - The Trouble with Distributed Systems]].
