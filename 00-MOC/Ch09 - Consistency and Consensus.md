---
tags:
  - ddia
  - moc
  - consistency
  - consensus
  - distributed-data
part: "Part II - Distributed Data"
chapter: "Ch09"
status: complete
aliases:
  - Chapter 9
  - Consistency and Consensus
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch05 - Replication]]"
  - "[[Ch06 - Partitioning]]"
  - "[[Ch07 - Transactions]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[Ch10 - Batch Processing]]"
---

# Chapter 9: Consistency and Consensus

> [!important] Bức tranh toàn cảnh (The Big Picture)
> Trong [[Ch08 - The Trouble with Distributed Systems]], ta đã thấy mọi thứ đều có thể hỏng hóc trong hệ thống phân tán (mất/trễ gói tin, đồng hồ sai lệch, GC pause, node sập bất ngờ). Cách tốt nhất để xây dựng hệ thống chịu lỗi là **tìm ra các trừu tượng tổng quát có cam kết mạnh (abstractions with useful guarantees)**, cài đặt chuẩn một lần, rồi để ứng dụng dựa vào đó — giống như Transaction ở [[Ch07 - Transactions]]. Chương 9 khảo sát ba trụ cột liên kết chặt chẽ với nhau của các cam kết đó: **Linearizability** (ảo giác chỉ có một bản sao duy nhất), **Ordering & Causality** (thứ tự nhân quả và Total Order Broadcast), và **Consensus** (nghệ thuật để mọi node cùng đồng thuận trên một quyết định không thể đảo ngược).

---

## Danh sách 5 Note chuyên sâu của Chương 9

1. [[01 - Linearizability (Tính tuyến tính hóa)]]
   *Từ Eventual Consistency (convergence) đến Linearizability (recency guarantee); ví dụ World Cup 2014 (Figure 9-1); định nghĩa hình thức trên register với `read`, `write`, `cas` (Figure 9-2, 9-3, 9-4); phân biệt rạch ròi Linearizability vs. Serializability (Strict Serializability / Strong-1SR, 2PL vs. SSI).*
2. [[02 - Relying on, Implementing, and the Cost of Linearizability]]
   *3 bài toán cần Linearizability (Locks/Leader election, Uniqueness constraints, Cross-channel timing dependencies — Figure 9-5); khả năng linearizable của 4 mô hình replication (Single-leader, Consensus, Multi-leader, Leaderless Dynamo-style với `w+r>n` vẫn hỏng ở Figure 9-6); cái giá của Linearizability: Định lý CAP (Figure 9-7, "Consistent or Available when Partitioned"), multi-core CPU cache/store buffer, và giới hạn độ trễ của Attiya & Welch.*
3. [[03 - Ordering Guarantees, Causality, and Lamport Timestamps]]
   *Thứ tự và Tính nhân quả (6 ví dụ xuyên suốt sách); Partial Order vs. Total Order; Causal Consistency (mô hình mạnh nhất không bị CAP hay độ trễ mạng làm chậm); 3 cách sinh sequence number hỏng về nhân quả; Lamport Timestamps `(counter, node ID)` (Figure 9-8) vs. Version Vectors; tại sao Timestamp Ordering vẫn chưa đủ để chốt thứ tự thời gian thực.*
4. [[04 - Total Order Broadcast and Distributed Transactions (2PC)]]
   *Total Order Broadcast (Atomic Broadcast) và State Machine Replication; sự tương đương toán học giữa Total Order Broadcast, Linearizable CAS Register, và Consensus; định lý bất khả thi FLP; Two-Phase Commit (2PC) (Figure 9-9),Coordinator failure & trạng thái in-doubt (Figure 9-10), 3PC; Distributed Transactions thực tế (XA/JTA, exactly-once message processing, giữ lock khi in-doubt, orphaned transactions & heuristic decisions).*
5. [[05 - Fault-Tolerant Consensus and Coordination Services]]
   *4 thuộc tính của Fault-Tolerant Consensus (Uniform agreement, Integrity, Validity, Termination); quorum đa số; VSR, Paxos, Raft, Zab; giải bài toán con gà-quả trứng bằng Epoch Numbering & overlapping quorums; hạn chế của consensus; ZooKeeper, etcd, Consul (Google Chubby) với 4 tính năng (linearizable atomic ops, `zxid` fencing tokens, ephemeral nodes, watches), outsourcing điều phối trên 3–5 nodes, service discovery & membership services.*

---

## Tổng kết Chương 9 (Chapter Summary — Theo mạch sách DDIA)

Trong chương này, chúng ta đã khảo sát chủ đề **Tính nhất quán (Consistency)** và **Đồng thuận (Consensus)** từ nhiều góc độ:

### 1. Linearizability vs. Causality
- **Linearizability** ([[01 - Linearizability (Tính tuyến tính hóa)]]) cố gắng tạo ra ảo giác rằng dữ liệu chỉ có **một bản sao duy nhất** và mọi thao tác diễn ra nguyên tử theo thời gian thực. Dù rất dễ hiểu (giống biến trong chương trình đơn luồng), cái giá của nó là **chậm** (đặc biệt khi độ trễ mạng lớn) và **mất availability** khi mạng bị chia cắt ([[02 - Relying on, Implementing, and the Cost of Linearizability]]).
- **Causality** ([[03 - Ordering Guarantees, Causality, and Lamport Timestamps]]) đặt ra một thứ tự yếu hơn (**partial order** thay vì *total order*): lịch sử dữ liệu có thể rẽ nhánh và gộp nhánh cho các thao tác đồng thời. **Causal consistency** loại bỏ được chi phí điều phối đắt đỏ của linearizability và bền bỉ hơn trước sự cố mạng.
- Tuy nhiên, ngay cả khi đã bắt được thứ tự nhân quả (như dùng **Lamport timestamps**), ta vẫn không giải quyết được các bài toán cần biết **khi nào thứ tự đã được chốt** (như đảm bảo username duy nhất tại thời điểm đăng ký). Bài toán đó dẫn thẳng tới **Consensus**.

### 2. Sự tương đương giữa các bài toán quy về Consensus
Đạt được **Consensus** nghĩa là mọi node cùng nhất trí trên một quyết định và quyết định đó là **không thể thu hồi**. Rất nhiều bài toán cốt lõi trong hệ thống phân tán thực chất **có thể quy giản về Consensus và tương đương lẫn nhau** (giải được một cái là biến đổi được sang các cái còn lại):
1. **Linearizable compare-and-set registers:** Quyết định nguyên tử có cập nhật giá trị dựa trên giá trị hiện tại hay không.
2. **Atomic transaction commit:** Quyết định *commit* hay *abort* một distributed transaction ([[04 - Total Order Broadcast and Distributed Transactions (2PC)]]).
3. **Total order broadcast:** Quyết định thứ tự giao các tin nhắn tới mọi node.
4. **Locks and leases:** Quyết định client nào giành được quyền sở hữu lock khi nhiều client cùng tranh chấp.
5. **Membership / coordination service:** Dựa trên failure detector (timeouts), quyết định node nào còn sống và node nào bị coi là đã chết.
6. **Uniqueness constraint:** Khi nhiều transaction đồng thời tạo bản ghi trùng key, quyết định cho cái nào thành công và cái nào lỗi ràng buộc.

### 3. Ba cách xử lý khi Single Leader sập
Nếu chỉ có một node hoặc giao toàn quyền quyết định cho một **Leader** duy nhất, mọi bài toán trên đều trở nên đơn giản. Nhưng khi Leader sập hoặc mất kết nối mạng, hệ thống sẽ bị kẹt. Có **3 cách xử lý**:
1. **Chờ Leader hồi phục** và chấp nhận hệ thống bị treo trong lúc chờ (cách nhiều **XA/JTA coordinators** làm). Cách này **không** giải quyết trọn vẹn consensus vì vi phạm thuộc tính *termination* (Leader chết hẳn là treo vĩnh viễn).
2. **Failover thủ công** bởi con người (nhiều RDBMS truyền thống chọn cách này — một dạng consensus kiểu *"act of God"* từ bên ngoài hệ thống, tốc độ bị giới hạn bởi tốc độ phản ứng của con người).
3. **Dùng thuật toán tự động bầu Leader mới** ([[05 - Fault-Tolerant Consensus and Coordination Services]]): đòi hỏi một thuật toán **Consensus chịu lỗi** đã được kiểm chứng kỹ lưỡng để chống chọi với mọi sự cố mạng ở Chương 8.

Dù một hệ thống single-leader có thể cung cấp linearizability mà không cần chạy consensus trên *mỗi* lệnh ghi, nó vẫn cần consensus để duy trì và chuyển giao ngôi vị Leader. Các công cụ như **ZooKeeper** đóng vai trò "thuê ngoài" dịch vụ consensus, failure detection và membership cho ứng dụng (dù vẫn cần cẩn trọng khi sử dụng, nó an toàn hơn rất nhiều so với việc tự cài đặt thuật toán đồng thuận từ đầu).

Ngược lại, không phải hệ thống nào cũng cần consensus toàn cục: các hệ thống **multi-leader** và **leaderless** thường không dùng global consensus — xung đột phát sinh là hệ quả tất yếu, và đôi khi ta chỉ cần chấp nhận sống thiếu linearizability và làm việc với lịch sử dữ liệu rẽ nhánh/gộp nhánh.

> [!tip] Lời khuyên thực tiễn (Practical Takeaway)
> Đừng tự viết thuật toán đồng thuận hoặc distributed lock từ đầu: nếu bài toán thực sự cần linearizability, uniqueness constraint, hay leader election chịu lỗi, hãy "thuê ngoài" cho **ZooKeeper / etcd** (hoặc dùng single-leader DB với cấu hình failover chuẩn); còn nếu ưu tiên độ trễ thấp và khả dụng khi đứt mạng, hãy chọn **causal consistency** hoặc các mô hình yếu hơn thay vì trả giá đắt cho linearizability ở mọi nơi.

*(Chương 9 khép lại **Part II: Distributed Data** — từ Replication [Ch05], Partitioning [Ch06], Transactions [Ch07], Sự cố phân tán [Ch08] đến Nhất quán & Đồng thuận [Ch09]. Trong [[Ch10 - Batch Processing]] ở **Part III: Derived Data**, ta sẽ chuyển sang cách kết hợp nhiều hệ thống lưu trữ rời rạc để xây dựng các ứng dụng dữ liệu quy mô lớn).*
