---
tags:
  - ddia
  - distributed-data
  - total-order-broadcast
  - distributed-transactions
  - two-phase-commit
  - xa-transactions
part: "Part II - Distributed Data"
chapter: "Ch09"
status: complete
aliases:
  - Total Order Broadcast
  - Atomic Broadcast
  - Two-Phase Commit
  - 2PC
  - Three-Phase Commit
  - XA Transactions
related:
  - "[[Ch09 - Consistency and Consensus]]"
  - "[[03 - Ordering Guarantees, Causality, and Lamport Timestamps]]"
  - "[[05 - Fault-Tolerant Consensus and Coordination Services]]"
  - "[[Ch07 - Transactions]]"
  - "[[Ch11 - Stream Processing]]"
---

# 04 - Total Order Broadcast and Distributed Transactions (2PC)

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Total Order Broadcast** (phát tán thứ tự toàn phần) giải quyết bài toán *chốt thứ tự* mà Lamport timestamp bỏ ngỏ: mọi message được gửi đáng tin cậy và đến mọi node theo **cùng một thứ tự cố định không thể chèn ngang về quá khứ**. Về mặt toán học, **Total Order Broadcast**, **Linearizable CAS register**, và **Consensus** là **tương đương nhau**. Trong khi đó, **Two-Phase Commit (2PC)** giải quyết bài toán *atomic commit* cho transaction phân tán nhưng là một **blocking protocol** — dễ khiến hệ thống treo cứng và giữ lock vô thời hạn nếu Coordinator sập.

---

## 1. Total Order Broadcast (Atomic Broadcast)

Single-leader replication thực chất đang tạo ra một thứ tự toàn phần bằng cách dồn mọi lệnh ghi qua một nhân CPU của Leader. Khó khăn nằm ở việc mở rộng vượt quá sức chịu đựng của một leader và xử lý failover khi leader chết. Trong khoa học máy tính, bài toán này gọi là **Total Order Broadcast** (hay *Atomic Broadcast*, *Total Order Multicast*).

Một thuật toán Total Order Broadcast đúng đắn phải luôn thỏa mãn **hai thuộc tính an toàn (safety properties)** ngay cả khi node sập hoặc mạng lỗi (bằng cách retry tới khi mạng thông):
1. **Reliable delivery (Gửi tin tin cậy):** Không mất tin nhắn nào — nếu một tin nhắn được giao cho một node, nó phải được giao cho *tất cả* các node.
2. **Totally ordered delivery (Giao tin theo thứ tự toàn phần):** Tin nhắn được giao tới *mọi* node theo **cùng một thứ tự**.

*(Lưu ý: Với database phân mảnh có leader riêng mỗi partition, thứ tự thường chỉ được đảm bảo trong từng partition; muốn có total order xuyên partition cần điều phối thêm).*

### Ứng dụng của Total Order Broadcast
- **Database Replication (State Machine Replication):** Nếu mỗi tin nhắn là một lệnh ghi và mọi replica áp dụng các tin nhắn theo đúng thứ tự nhận được, trạng thái các replica sẽ nhất quán tuyệt đối (chỉ lệch tạm thời do replication lag).
- **Serializable Transactions:** Chạy các deterministic stored procedures theo đúng thứ tự của log (như Actual Serial Execution ở [[Ch07 - Transactions]]).
- **Append-only Log & Fencing Tokens:** Giao một tin nhắn tương đương *append* vào cuối log. Thứ tự đã chốt tại thời điểm giao — không node nào được phép chèn ngược một tin nhắn vào vị trí cũ. Số thứ tự tăng dần trong log có thể dùng làm **fencing token** (ví dụ `zxid` trong ZooKeeper).

---

## 2. Sự tương đương giữa Total Order Broadcast, Linearizable Storage và Consensus

Total Order Broadcast bản chất là **bất đồng bộ (asynchronous)**: tin nhắn chắc chắn đến đúng thứ tự, nhưng không đảm bảo *khi nào* đến (một replica có thể bị trễ). Ngược lại, **Linearizability** là cam kết về **độ mới (recency)**. Tuy nhiên, hai khái niệm này có thể chuyển hóa qua lại cho nhau:

1. **Xây dựng Linearizable CAS Storage từ Total Order Broadcast:**
   - Để đăng ký username duy nhất (tương đương `cas(username, null, user_id)`):
     1. Append một tin nhắn yêu cầu chiếm username vào log (Total Order Broadcast).
     2. Đọc log và chờ tới khi tin nhắn của chính mình được giao lại.
     3. Kiểm tra các tin nhắn cùng đòi username đó: nếu tin nhắn của mình đứng **đầu tiên**, commit thành công; nếu có tin nhắn của người khác đứng trước, **abort**.
   - Quy trình này đảm bảo **linearizable writes** (và **sequential consistency** / *timeline consistency*), nhưng **chưa đảm bảo linearizable reads** nếu đọc từ bản sao cập nhật bất đồng bộ. Để đọc linearizable, ta phải: (a) đưa cả lệnh đọc đi qua log như một tin nhắn (cách *quorum reads* của **etcd**), hoặc (b) hỏi vị trí log mới nhất một cách linearizable và chờ đọc bắt kịp vị trí đó (hàm `sync()` của **ZooKeeper**), hoặc (c) đọc từ replica cập nhật đồng bộ (như *chain replication*).
2. **Xây dựng Total Order Broadcast từ Linearizable Storage:**
   - Giả sử có một số nguyên linearizable hỗ trợ thao tác nguyên tử `increment-and-get`. Mỗi khi gửi tin nhắn, ta tăng biến này lấy số thứ tự rồi đính vào tin nhắn. Khác với Lamport timestamp, dãy số này **không có khoảng trống (no gaps)**: nếu node đã giao tin số `4` và nhận tin số `6`, nó biết chắc phải đợi tin số `5` trước khi giao tin số `6`.

> [!important] Kết luận lý thuyết sâu sắc
> Có thể chứng minh toán học rằng: **Linearizable `compare-and-set` (hoặc `increment-and-get`) register**, **Total Order Broadcast**, và **Consensus** đều **tương đương nhau** — giải được một bài toán là chuyển đổi được sang lời giải cho hai bài toán còn lại.

---

## 3. Distributed Transactions, FLP Impossibility & Two-Phase Commit (2PC)

Bài toán **Consensus** (đồng thuận) xuất hiện ở hai kịch bản lớn: **Leader Election** (tránh split brain) và **Atomic Commit** (trong multi-node / multi-partition transaction: hoặc *tất cả* các node cùng commit, hoặc *tất cả* cùng abort/rollback).

- **Định lý bất khả thi FLP (Fischer, Lynch, Paterson):** Trong mô hình hệ thống bất đồng bộ thuần túy (thuật toán tất định, không dùng đồng hồ hay timeout), **không tồn tại thuật toán consensus nào** luôn đạt được đồng thuận nếu có nguy cơ một node bị crash. Tuy nhiên, hệ thống thực tế vẫn giải được consensus nhờ cho phép dùng **timeouts** (nghi ngờ node chết) hoặc số ngẫu nhiên.

### 3.1 Từ Single-Node Commit đến Two-Phase Commit (2PC)
Trên 1 node đơn lẻ, atomicity do bộ điều khiển đĩa cứng (disk controller) định đoạt tại khoảnh khắc ghi bản ghi commit vào Write-Ahead Log (WAL). Nhưng khi transaction trải rộng trên nhiều node (như term-partitioned secondary index hay multi-partition transaction), không thể chỉ gửi lệnh commit thẳng tới từng node vì node này có thể vi phạm ràng buộc/mất gói tin/crash trong khi node kia commit xong — mà **commit là không thể thu hồi (irrevocable)** (vì dữ liệu đã commit có thể đã bị transaction khác đọc theo mức *Read Committed*).

**Two-Phase Commit (2PC)** giải quyết bài toán này bằng cách bổ sung một thành phần mới gọi là **Coordinator** (hay *Transaction Manager*) và chia quá trình commit làm 2 pha (Figure 9-9):

![[fig-9-09.png]]
*Figure 9-9: Một lần thực thi thành công của giao thức Two-Phase Commit (2PC).*

**Guided Walkthrough (Figure 9-9):**
- Ứng dụng lấy global transaction ID từ **Coordinator** và thực hiện các thao tác `write data` trên **Database 1** và **Database 2** (gọi là các *participants*), mỗi bên đều giữ **locks held by transaction** (thanh màu xám chạy dài ở cả hai DB).
- **Phase 1 (Prepare):** Coordinator gửi `prepare` tới cả Database 1 và Database 2. Mỗi participant phải ghi toàn bộ dữ liệu xuống đĩa (chịu được cả mất điện/crash) và kiểm tra mọi xung đột/ràng buộc. Nếu chắc chắn commit được, cả hai trả lời `yes` — **điểm không thể quay đầu thứ nhất**: participant từ bỏ quyền tự ý abort.
- **Phase 2 (Commit):** Khi nhận đủ `yes` từ **tất cả** participants, Coordinator ghi quyết định vào transaction log cục bộ trên đĩa (**commit point** — **điểm không thể quay đầu thứ hai**), rồi gửi lệnh `commit` tới cả hai DB. Nếu bất kỳ participant nào trả `no` hoặc timeout ở Phase 1, Coordinator gửi `abort` ở Phase 2. Sau khi nhận `commit`, Database 1 và Database 2 hoàn tất commit, trả `ok` và giải phóng các thanh lock màu xám. Nếu lệnh `commit` ở Phase 2 bị rớt mạng, Coordinator phải **retry vô thời hạn** cho tới khi thành công.

*(Lưu ý: Đừng nhầm **2PC** [atomic commit phân tán] với **2PL — Two-Phase Locking** [cô lập serializable trong Chương 7] — hai khái niệm hoàn toàn khác nhau).*

### 3.2 Điểm yếu chí mạng: Coordinator Failure (Figure 9-10) & 3PC
Nếu Coordinator sập *trước khi* gửi `prepare`, participants có thể tự abort an toàn. Nhưng nếu Coordinator sập *sau khi* participant đã bỏ phiếu `yes` (Figure 9-10), participant rơi vào trạng thái **in doubt (uncertain)** — không dám tự abort (vì có thể DB khác đã commit) và cũng không dám tự commit (vì có thể DB khác đã abort):

![[fig-9-10.png]]
*Figure 9-10: Coordinator bị sập sau khi các participant đã bỏ phiếu "yes". Database 1 bị kẹt ở trạng thái "prepared" và không biết phải commit hay abort.*

**Guided Walkthrough (Figure 9-10):**
- Sau Phase 1 (`prepare` $\rightarrow$ `yes` từ cả hai DB), Coordinator ghi log quyết định commit và bắt đầu Phase 2.
- Coordinator gửi kịp `commit` tới **Database 2** (Database 2 commit và trả `ok`, nhưng phản hồi `ok` không tới được vì Coordinator đã nổ/crash: thanh màu xám `crashed`).
- **Database 1** không bao giờ nhận được lệnh `commit` hay `abort` nên bị kẹt cứng ở trạng thái **`stuck in "prepared" state`**, buộc phải chờ cho tới khi Coordinator hồi phục và đọc lại transaction log trên đĩa.

Vì đặc tính có thể bị treo chờ Coordinator này, 2PC là một **blocking atomic commit protocol**. Thuật toán **Three-Phase Commit (3PC)** được đề xuất để tránh blocking, nhưng 3PC giả định mạng có độ trễ hữu hạn (*bounded delay*) và đòi hỏi một *perfect failure detector* — điều bất khả thi trên mạng thực tế có độ trễ không giới hạn ([[Ch08 - The Trouble with Distributed Systems]]). Do đó thực tế vẫn phải dùng 2PC.

---

## 4. Distributed Transactions trong thực tế (XA Transactions & Hệ lụy)

Cần phân biệt rõ 2 loại transaction phân tán:
1. **Database-internal distributed transactions** (ví dụ **VoltDB**, **MySQL Cluster NDB**): các node chạy cùng một phần mềm DB nên có thể tối ưu giao thức riêng, hoạt động khá tốt.
2. **Heterogeneous distributed transactions** (khác công nghệ, ví dụ DB + Message Broker, dùng chuẩn **X/Open XA** ra đời năm 1991): hỗ trợ trên nhiều RDBMS (PostgreSQL, MySQL, DB2, SQL Server, Oracle) và message brokers (ActiveMQ, HornetQ, MSMQ, IBM MQ) thông qua các binding như **JTA** (Java EE), **JDBC**, **JMS**, với coordinator như **Narayana, JOTM, BTM, MSDTC**. Ưu điểm lớn nhất là đạt được **exactly-once message processing** (commit đồng thời việc xác nhận đã đọc message từ queue và ghi kết quả vào DB).

> [!warning] Những cái giá vận hành cực đắt của 2PC / XA
> - **Hiệu năng tụt dốc:** Distributed transactions trong **MySQL chậm hơn gấp 10 lần** so với single-node transactions do phải `fsync` nhiều lần và tốn thêm các vòng network round-trips.
> - **Giữ lock khi in-doubt:** Một transaction đang `in doubt` phải giữ nguyên mọi row-level exclusive locks (và shared locks nếu dùng 2PL) cho tới khi Coordinator sống lại (20 phút hoặc mãi mãi nếu log Coordinator bị hỏng — gọi là **orphaned in-doubt transactions**). Khởi động lại DB cũng không giải phóng được các lock này! Quản trị viên buộc phải can thiệp thủ công bằng **heuristic decisions** (nói giảm nói tránh cho việc *phá vỡ atomicity*).
> - **Coordinator trở thành Single Point of Failure & phá vỡ tính Stateless:** Trong XA, Coordinator thường là thư viện nhúng thẳng vào application server và ghi log ra đĩa cục bộ. Application server mất tính *stateless*, không thể tự do thêm/xóa node.
> - **Lowest common denominator & khuếch đại lỗi:** XA không phát hiện được deadlock xuyên hệ thống, không chạy được với SSI, và vì 2PC đòi hỏi **100% participants** phải phản hồi mới commit được, chỉ cần 1 thành phần lỗi là cả transaction sập theo (**amplifying failures**).

---

## 5. Liên kết mở rộng
- Tiếp theo: [[05 - Fault-Tolerant Consensus and Coordination Services]] — Các thuật toán đồng thuận chịu lỗi thực thụ (Paxos, Raft, Zab, VSR) và vai trò của ZooKeeper / etcd.
- Liên quan: [[03 - Ordering Guarantees, Causality, and Lamport Timestamps]], [[Ch07 - Transactions]], [[Ch11 - Stream Processing]].
