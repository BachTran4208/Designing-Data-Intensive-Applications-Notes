---
tags:
  - ddia
  - moc
  - transactions
  - distributed-data
part: "Part II - Distributed Data"
chapter: "Ch07"
status: complete
aliases:
  - Chapter 7
  - Transactions
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch06 - Partitioning]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# Chapter 7: Transactions

> [!important] Bức tranh toàn cảnh (The Big Picture)
> **Transaction** (giao dịch) là lớp trừu tượng hóa cho phép ứng dụng gom nhiều thao tác đọc và ghi vào một đơn vị logic duy nhất: hoặc **tất cả cùng thành công (`commit`)**, hoặc **tất cả cùng thất bại (`abort`)** để ứng dụng có thể thử lại an toàn. Nhờ đó, một lớp lớn các lỗi phần cứng, lỗi phần mềm và xung đột đồng thời phức tạp được quy gọn về một cơ chế `abort & retry` đơn giản. Trong chương này, chúng ta giải phẫu ý nghĩa thực sự của **ACID**, đi sâu vào các **mức cô lập yếu** (*Read Committed*, *Snapshot Isolation / MVCC*) cùng các lỗi tinh vi mà chúng để lọt (*Lost Updates*, *Write Skew*, *Phantoms*), và cuối cùng phân tích ba cách đạt được **Serializability** thực sự (*Actual Serial Execution*, *2PL*, và *SSI*).

---

## Danh sách 5 Note chuyên sâu của Chương 7

1. [[01 - The Meaning of ACID and Single-Object vs Multi-Object Operations]]
   *Bối cảnh System R (1975) & NoSQL; giải phẫu **ACID** (Atomicity/Abortability, 4 nghĩa của Consistency, Isolation với Figure 7-1, Durability với 8 rủi ro thực tế kể cả SSD); **Single-Object vs Multi-Object** (email & unread counter — Figure 7-2, Figure 7-3), 3 lý do cần multi-object transactions, và 5 cạm bẫy khi xử lý abort & retry.*
2. [[02 - Weak Isolation Levels (Read Committed and Snapshot Isolation)]]
   *Tại sao các mức cô lập yếu phổ biến dù gây rủi ro tài chính; **Read Committed** (chống dirty reads Figure 7-4 & dirty writes Figure 7-5, row-level write locks + lưu bản cũ/mới); **Read Skew** (Figure 7-6); **Snapshot Isolation & MVCC** (PostgreSQL `txid`, `created_by`/`deleted_by` — Figure 7-7, 4 quy tắc hiển thị, index với MVCC & Copy-on-Write B-trees); sự hỗn loạn tên gọi **Repeatable Read**.*
3. [[03 - Preventing Lost Updates, Write Skew, and Phantoms]]
   *5 kỹ thuật chống **Lost Updates** (Atomic writes, `SELECT FOR UPDATE` Example 7-1, tự động phát hiện dưới Snapshot Isolation & ngoại lệ MySQL InnoDB, Compare-and-Set, Siblings/CRDTs vs LWW); **Write Skew** (bài toán bác sĩ trực — Figure 7-8, đặt phòng họp Example 7-2, multiplayer game, username, double-spending); **Phantoms** và giải pháp bất đắc dĩ **Materializing Conflicts**.*
4. [[04 - Serializability (Actual Serial Execution and Two-Phase Locking)]]
   *3 con đường đạt **Serializability**; **Actual Serial Execution** (VoltDB, Redis, Datomic; đóng gói vào **Stored Procedures** — Figure 7-9; mở rộng qua single-partition vs cross-partition ~1,000 writes/s); **Two-Phase Locking (2PL)** (phân biệt với 2PC, shared/exclusive locks, tail latency & deadlocks, **Predicate Locks** và **Index-Range Locks / Next-Key Locking**).*
5. [[05 - Serializable Snapshot Isolation (SSI)]]
   *So sánh Pessimistic (2PL, Serial) vs Optimistic (OCC); đột phá của **SSI** trên nền MVCC (PostgreSQL 9.1+, FoundationDB); phát hiện quyết định dựa trên **tiền đề lỗi thời**: (1) Stale MVCC reads — Figure 7-10 và (2) Writes ảnh hưởng prior reads qua tripwire index-range — Figure 7-11; đánh giá hiệu năng vượt trội của SSI.*

---

## Tổng kết Chương 7 (Chapter Summary — Theo mạch sách DDIA)

Transaction là một lớp trừu tượng hóa giúp ứng dụng có thể "giả vờ" như một số lỗi đồng thời (*concurrency problems*) và một số sự cố phần cứng/phần mềm không hề tồn tại. Một lớp lỗi khổng lồ được thu gọn về thao tác **hủy giao dịch (`abort`)** đơn giản, và ứng dụng chỉ cần thử lại (*retry*).

Không phải mọi ứng dụng đều cần đến transaction (ví dụ: ứng dụng chỉ đọc/ghi từng bản ghi đơn lẻ có thể không cần). Nhưng với các mẫu truy cập phức tạp hơn (như giữ dữ liệu phi chuẩn hóa đồng bộ với dữ liệu nguồn), thiếu transaction sẽ khiến việc suy luận về hậu quả của các truy cập đan xen trở nên cực kỳ khó khăn.

### 1. Sáu loại dị thường đồng thời (Concurrency Anomalies)
Trong chương này, chúng ta đã đi sâu vào kiểm soát đồng thời (*concurrency control*) qua các mức cô lập (*Read Committed*, *Snapshot Isolation / Repeatable Read*, và *Serializable*) và 6 loại *race condition*:

- **Dirty reads (Đọc bẩn):** Một client đọc phải dữ liệu do client khác ghi nhưng **chưa commit**. Mức *Read Committed* và các mức mạnh hơn ngăn chặn lỗi này.
- **Dirty writes (Ghi đè bẩn):** Một client ghi đè lên dữ liệu mà client khác đã ghi nhưng **chưa commit**. Hầu hết mọi hệ thống hỗ trợ transaction đều ngăn chặn lỗi này.
- **Read skew / Nonrepeatable reads (Lệch đọc):** Một client nhìn thấy các phần khác nhau của cơ sở dữ liệu tại các **mốc thời gian khác nhau**. Được ngăn chặn phổ biến nhất bằng **Snapshot Isolation** (cho phép đọc từ một *consistent snapshot* tại một thời điểm, thường triển khai bằng **MVCC**).
- **Lost updates (Mất cập nhật):** Hai client cùng thực hiện chu trình *read-modify-write* song song, người ghi sau vô tình ghi đè làm mất thay đổi của người trước. Một số triển khai Snapshot Isolation (PostgreSQL, Oracle, SQL Server) tự động phát hiện và ngăn lỗi này, trong khi số khác (như MySQL/InnoDB) đòi hỏi khóa thủ công (`SELECT FOR UPDATE`).
- **Write skew (Lệch ghi):** Một transaction đọc dữ liệu, ra quyết định dựa trên giá trị vừa đọc rồi ghi kết quả xuống; nhưng vào thời điểm ghi, **tiền đề của quyết định đó không còn đúng nữa**. **Chỉ Serializable isolation mới ngăn được triệt để dị thường này.**
- **Phantom reads (Đọc bóng ma):** Một transaction đọc các đối tượng thỏa mãn một điều kiện tìm kiếm, và một client khác thực hiện lệnh ghi làm thay đổi kết quả của tìm kiếm đó. Snapshot Isolation ngăn được phantom trong truy vấn chỉ đọc, nhưng phantom trong ngữ cảnh Write Skew đòi hỏi cơ chế đặc biệt như **Index-Range Locks**.

### 2. Ba phương pháp đạt được Serializability
Các mức cô lập yếu chỉ bảo vệ khỏi một phần các dị thường trên và đẩy phần còn lại cho lập trình viên tự lo thủ công. Chỉ **Serializable isolation** bảo vệ toàn diện khỏi tất cả, với 3 cách triển khai chính:

1. **Literally executing transactions in a serial order ([[04 - Serializability (Actual Serial Execution and Two-Phase Locking)]]):** Nếu mỗi transaction chạy cực nhanh (nằm trong RAM qua stored procedures) và thông lượng ghi đủ nhỏ để 1 nhân CPU xử lý (hoặc chia partition tốt), đây là cách đơn giản và hiệu quả.
2. **Two-Phase Locking — 2PL ([[04 - Serializability (Actual Serial Execution and Two-Phase Locking)]]):** Chuẩn mực suốt nhiều thập kỷ, nhưng nhiều ứng dụng né tránh vì chi phí khóa, deadlock và độ trễ đuôi bất ổn khi có tranh chấp.
3. **Serializable Snapshot Isolation — SSI ([[05 - Serializable Snapshot Isolation (SSI)]]):** Thuật toán hiện đại khắc phục phần lớn nhược điểm của hai cách trên. Dùng hướng tiếp cận **lạc quan (*optimistic*)**: cho phép transaction chạy tự do không block trên nền Snapshot Isolation, đến lúc `commit` mới kiểm tra và chỉ `abort` nếu phát hiện thực thi không tuần tự hóa được.

> [!tip] Lời khuyên thực tiễn (Practical Takeaway)
> Đừng bao giờ tin mù quáng vào nhãn "ACID" hay "Repeatable Read" của một cơ sở dữ liệu — hãy kiểm tra chính xác nó đang dùng cơ chế nào bên dưới (ví dụ: MySQL InnoDB `repeatable read` không tự phát hiện *lost updates*, còn PostgreSQL 9.1+ `serializable` dùng **SSI**). Với mọi nghiệp vụ có nhiều bước đọc-rồi-ghi đan xen hoặc ràng buộc đa đối tượng, nếu hiệu năng cho phép, hãy ưu tiên **Serializable (đặc biệt là SSI)** thay vì tự vá víu bằng khóa thủ công dễ sót.

*(Chương 7 đã khảo sát transaction chủ yếu trên một máy đơn. Khi mở rộng sang môi trường phân tán nhiều máy — nơi mạng chập chờn, đồng hồ lệch pha và các node có thể sập từng phần — ta cần đối mặt với những thách thức khắc nghiệt hơn ở [[Ch08 - The Trouble with Distributed Systems]])*.
