---
tags:
  - ddia
  - moc
  - replication
  - distributed-data
part: "Part II - Distributed Data"
chapter: "Ch05"
status: complete
aliases:
  - Chapter 5
  - Replication
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch06 - Partitioning]]"
  - "[[Ch07 - Transactions]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# Chapter 5: Replication

> [!important] Bức tranh toàn cảnh (The Big Picture)
> **Replication** là việc duy trì bản sao của cùng một dữ liệu trên nhiều máy kết nối qua mạng (trong Chương 5, ta tạm giả định toàn bộ tập dữ liệu đủ nhỏ để nằm gọn trên mỗi máy; bài toán chia nhỏ dữ liệu vượt quá 1 máy sẽ xét ở [[Ch06 - Partitioning]]). Nếu dữ liệu đứng yên không đổi, việc sao chép rất dễ; **toàn bộ cái khó của replication nằm ở việc xử lý các thay đổi (writes) theo thời gian** qua ba mô hình kiến trúc chính: **Single-Leader**, **Multi-Leader**, và **Leaderless Replication**.

---

## Danh sách 5 Note chuyên sâu của Chương 5

1. [[01 - Leaders and Followers (Single-Leader Replication)]]
   *Leader-based replication (Figure 5-1), Synchronous vs. Asynchronous & Semi-synchronous (Figure 5-2), thiết lập Follower mới (consistent snapshot + LSN/binlog), Catch-up recovery, Failover (Split brain, sự cố GitHub), và 4 cách triển khai Replication Log (Statement, WAL shipping, Logical/Row-based, Trigger-based).*
2. [[02 - Problems with Replication Lag]]
   *Read-scaling architecture & Eventual consistency; 3 dị thường và 3 cam kết tương ứng: **Read-after-write** (Figure 5-3), **Monotonic reads** (Figure 5-4), **Consistent prefix reads** (Figure 5-5), và vai trò của Transactions.*
3. [[03 - Multi-Leader Replication]]
   *3 kịch bản dùng (Đa datacenter Figure 5-6, Offline clients/CouchDB, Collaborative editing), Write conflicts (Figure 5-7), Conflict avoidance, LWW, On-write vs. On-read, CRDTs/OT, Topologies (Circular, Star, All-to-all — Figure 5-8) và lỗi đảo thứ tự nhân quả (Figure 5-9).*
4. [[04 - Leaderless Replication (Dynamo-Style)]]
   *Amazon Dynamo, Riak, Cassandra, Voldemort; ghi khi node sập + Read repair (Figure 5-10), Anti-entropy, Quorum $w + r > n$ (Figure 5-11), 6 giới hạn của quorum, Monitoring staleness, Sloppy quorums & Hinted handoff.*
5. [[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]
   *Ghi đồng thời (Figure 5-12), bẫy mất dữ liệu của Last Write Wins (LWW), quan hệ **Happens-Before** & Concurrency (Lamport), thuật toán theo dõi nhân quả giỏ hàng (Figure 5-13 & 5-14), gộp Siblings + Tombstones, và **Version Vectors** (Dotted Version Vectors trong Riak).*

---

## Tổng kết Chương 5 (Chapter Summary — Theo mạch sách DDIA)

Trong chương này, chúng ta đã khảo sát toàn diện bài toán sao chép dữ liệu (**replication**). Replication phục vụ cho bốn mục tiêu cốt lõi:
- **High availability (Độ sẵn sàng cao):** Giữ cho hệ thống tiếp tục chạy ngay cả khi một máy (hoặc nhiều máy, thậm chí cả một datacenter) bị sập.
- **Disconnected operation (Hoạt động ngoại tuyến):** Cho phép ứng dụng tiếp tục làm việc bình thường khi kết nối mạng bị gián đoạn.
- **Latency (Độ trễ thấp):** Đặt dữ liệu gần người dùng về mặt địa lý để tương tác nhanh hơn.
- **Scalability (Khả năng mở rộng):** Gánh được lưu lượng đọc lớn hơn sức chứa của một máy đơn lẻ bằng cách phân tán truy vấn đọc ra nhiều bản sao.

Dù mục tiêu nghe có vẻ đơn giản — giữ một bản sao giống nhau trên nhiều máy — replication thực chất là một bài toán cực kỳ hóc búa. Nó đòi hỏi tư duy cẩn trọng về tính đồng thời (*concurrency*) và mọi kịch bản lỗi có thể xảy ra (tối thiểu là node sập và đứt mạng, chưa kể các lỗi ngầm như hỏng dữ liệu âm thầm do bug phần mềm).

### 1. Ba thuật toán Replication chính
- **Single-leader replication ([[01 - Leaders and Followers (Single-Leader Replication)]]):** Client gửi mọi lệnh ghi tới một node duy nhất (Leader), và Leader gửi luồng sự kiện thay đổi xuống các bản sao khác (Followers). Đọc có thể thực hiện ở bất kỳ bản sao nào, nhưng đọc từ Follower có thể gặp dữ liệu cũ. **Phổ biến nhất** vì dễ hiểu và không phải lo giải quyết xung đột.
- **Multi-leader replication ([[03 - Multi-Leader Replication]]):** Client gửi mỗi lệnh ghi tới một trong nhiều Leader nodes; các Leader gửi luồng thay đổi cho nhau và cho các Followers.
- **Leaderless replication ([[04 - Leaderless Replication (Dynamo-Style)]]):** Client gửi mỗi lệnh ghi tới nhiều node và đọc từ nhiều node song song để phát hiện và sửa chữa các node giữ dữ liệu cũ.

*Đánh đổi:* Multi-leader và leaderless replication bền bỉ hơn trước các sự cố sập node, gián đoạn mạng và tăng vọt độ trễ — nhưng đổi lại **khó suy luận hơn nhiều** và chỉ cung cấp các cam kết nhất quán rất yếu (*weak consistency guarantees*).

### 2. Synchronous vs. Asynchronous & Ba cam kết dưới Replication Lag
Việc sao chép là đồng bộ hay bất đồng bộ tác động sâu sắc tới hành vi hệ thống khi có sự cố. Dù sao chép bất đồng bộ rất nhanh khi hệ thống chạy êm, bạn bắt buộc phải tính trước chuyện gì xảy ra khi **replication lag** tăng cao và server sập: nếu Leader sập và bạn đôn một Follower bất đồng bộ lên thay, các dữ liệu mới commit gần nhất có thể bị mất.

Để ứng phó với các dị thường do replication lag gây ra ([[02 - Problems with Replication Lag]]), ta có ba mô hình nhất quán hữu ích:
- **Read-after-write consistency:** Người dùng luôn nhìn thấy dữ liệu do chính họ vừa gửi lên.
- **Monotonic reads:** Sau khi đã thấy dữ liệu tại một thời điểm, người dùng không bao giờ bị thấy lại dữ liệu từ một thời điểm cũ hơn trước đó.
- **Consistent prefix reads:** Người dùng nhìn thấy dữ liệu ở trạng thái hợp lý về mặt nhân quả (ví dụ luôn thấy câu hỏi trước khi thấy câu trả lời).

### 3. Concurrency & Phát hiện xung đột
Cuối cùng, chúng ta đã phân tích bản chất đồng thời vốn có của multi-leader và leaderless replication: vì cho phép nhiều lệnh ghi xảy ra song song, xung đột chắc chắn phát sinh. Ta đã khảo sát định nghĩa *happens-before* và thuật toán dùng version number / **Version Vectors** ([[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]) để phân biệt thao tác kế thừa nhân quả với thao tác đồng thời, cũng như các phương pháp gộp cập nhật đồng thời (*siblings*, *tombstones*, *CRDTs*) mà không làm mất dữ liệu.

*(Trong [[Ch06 - Partitioning]], chúng ta sẽ tiếp tục khám phá nửa còn lại của dữ liệu phân tán: chia nhỏ một tập dữ liệu khổng lồ thành nhiều phân mảnh).*
