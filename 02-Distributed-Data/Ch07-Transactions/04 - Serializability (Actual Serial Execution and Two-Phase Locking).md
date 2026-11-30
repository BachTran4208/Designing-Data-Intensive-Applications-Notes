---
tags:
  - ddia
  - transactions
  - serializability
  - serial-execution
  - stored-procedures
  - two-phase-locking
  - 2pl
  - index-range-locks
part: "Part II - Distributed Data"
chapter: "Ch07"
status: complete
aliases:
  - Serializability
  - Actual Serial Execution
  - Stored Procedures
  - Two-Phase Locking
  - 2PL
  - Predicate Locks
  - Index-Range Locks
related:
  - "[[Ch07 - Transactions]]"
  - "[[03 - Preventing Lost Updates, Write Skew, and Phantoms]]"
  - "[[05 - Serializable Snapshot Isolation (SSI)]]"
  - "[[Ch06 - Partitioning]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 04 - Serializability (Actual Serial Execution and Two-Phase Locking)

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Serializable isolation** là mức cô lập mạnh nhất: đảm bảo kết quả cuối cùng của các transaction chạy song song luôn giống hệt như khi chúng chạy nối tiếp nhau từng cái một (*serially*), loại bỏ hoàn toàn mọi race condition (kể cả Write Skew và Phantoms). Có 3 cách triển khai chính: **(1) Thực thi tuần tự thực sự trên 1 luồng**, **(2) Two-Phase Locking (2PL)**, và **(3) Serializable Snapshot Isolation (SSI)**.

---

## 1. Tại sao cần Serializability?

Các mức cô lập yếu rất khó hiểu, tên gọi lại không thống nhất giữa các hãng (`repeatable read` ở mỗi DB một khác), khó kiểm tra tĩnh (*static analysis*), và các lỗi đồng thời lại mang tính ngẫu nhiên theo thời điểm (*nondeterministic*) nên gần như không thể tái hiện ổn định bằng test. Từ thập niên 1970, câu trả lời của giới nghiên cứu luôn là: **hãy dùng Serializable Isolation!**

---

## 2. Cách 1: Actual Serial Execution (Thực thi tuần tự thực sự)

Cách đơn giản nhất để tránh xung đột đồng thời là **xóa bỏ hoàn toàn sự đồng thời**: chỉ chạy **mỗi lần một transaction trên một luồng duy nhất (single thread)**.

Ý tưởng này từng bị coi là bất khả thi suốt 30 năm, nhưng từ khoảng **2007** trở đi đã trở nên khả thi nhờ 2 thay đổi lớn:
1. **RAM đủ rẻ:** Toàn bộ tập dữ liệu đang hoạt động (*active dataset*) có thể nằm gọn trong bộ nhớ RAM, giúp transaction chạy cực nhanh mà không phải chờ đọc đĩa.
2. **Bản chất của OLTP:** Các transaction OLTP thường rất ngắn, chỉ đọc/ghi vài bản ghi; còn các truy vấn phân tích chạy lâu (chỉ đọc) có thể tách ra chạy trên **Snapshot Isolation** bên ngoài vòng lặp tuần tự.

Các hệ thống tiêu biểu: **VoltDB / H-Store**, **Redis**, **Datomic**. Nhờ loại bỏ hoàn toàn chi phí điều phối khóa (*locking overhead*), một luồng đơn đôi khi còn nhanh hơn hệ thống đa luồng — nhưng thông lượng bị giới hạn bởi **1 nhân CPU**.

### Đóng gói Transaction vào Stored Procedures — Figure 7-9
Trong mô hình client/server tương tác truyền thống (*interactive transaction*), ứng dụng gửi từng câu SQL một, chờ kết quả qua mạng, tính toán rồi gửi tiếp câu sau. Nếu chạy đơn luồng mà lại chờ mạng giữa chừng các câu lệnh thì thông lượng sẽ tụt thê thảm. Do đó, các hệ thống thực thi tuần tự **cấm interactive transactions**, buộc ứng dụng gửi toàn bộ logic giao dịch xuống database một lần dưới dạng **Stored Procedure**:

![[fig-7-09.png]]
*Figure 7-9: Sự khác biệt giữa interactive transaction và stored procedure (dùng lại ví dụ bác sĩ trực ở Figure 7-8).*

**Giải thích từng bước theo Figure 7-9:**
- **Phía trên — Interactive transaction:**
  1. `Application` gửi `select count(*) from doctors where on_call = true and shift_id = 1234` qua một **network hop** tới `Query processor` -> xuống `Storage` -> trả về `2` qua mạng lại cho `Application`.
  2. `Application` tự kiểm tra `if (currently_on_call >= 2) { ... }`.
  3. `Application` lại gửi `update doctors set on_call = false where name = 'Bob' and shift_id = 1234` qua **network hop** thứ hai tới `Query processor` -> xuống `Storage` -> trả `ok`.
- **Phía dưới — Stored procedure:**
  1. `Application` chỉ mất **1 network hop** gửi lệnh `execute stored procedure take_doctor_off_call_if_safe with name = 'Bob', shift_id = 1234`.
  2. Toàn bộ chuỗi `select...` -> `2`, `if (...)...`, `update...` -> `ok` chạy khép kín cực nhanh giữa `Query processor` và `Storage` trên RAM, rồi trả `ok` một lần về `Application`.

#### Ưu & Nhược điểm của Stored Procedures
- **Nhược điểm lịch sử:** Ngôn ngữ cũ kỹ đặc thù từng hãng (`PL/SQL` của Oracle, `T-SQL` của SQL Server, `PL/pgSQL` của PostgreSQL), thiếu thư viện, khó debug, khó quản lý version control/deploy/monitoring, và code tệ chạy trong DB ảnh hưởng nặng hơn nhiều so với chạy trên app server.
- **Cải tiến hiện đại:** Dùng ngôn ngữ phổ thông: **VoltDB** dùng **Java/Groovy**, **Datomic** dùng **Java/Clojure**, **Redis** dùng **Lua**.
- **Replication bằng Stored Procedure:** VoltDB không sao chép dữ liệu ghi mà chạy lại đúng stored procedure đó trên từng replica — nên stored procedure bắt buộc phải **tất định (*deterministic*)** (ví dụ lấy ngày giờ hiện tại phải qua API tất định riêng).

### Mở rộng qua Partitioning (Phân mảnh)
Để vượt giới hạn 1 nhân CPU, có thể phân mảnh dữ liệu ([[Ch06 - Partitioning]]):
- **Single-partition transactions:** Nếu mỗi transaction chỉ chạm vào dữ liệu trên **1 partition**, mỗi nhân CPU phụ trách 1 partition chạy độc lập -> thông lượng tăng tuyến tính theo số nhân CPU.
- **Cross-partition transactions:** Nếu transaction chạm nhiều partition (rất hay gặp nếu có nhiều **secondary indexes**), hệ thống phải khóa đồng bộ (*lock-step*) qua tất cả các partition liên quan. VoltDB ghi nhận thông lượng ghi cross-partition chỉ đạt khoảng **~1,000 writes/giây** — chậm hơn hàng bậc so với single-partition và **không thể tăng thêm bằng cách gắn thêm máy**.

*(Lưu ý thêm: Nếu dữ liệu không nằm hết trong RAM, giải pháp là **anti-caching** — abort transaction, tải dữ liệu từ đĩa lên RAM bất đồng bộ rồi chạy lại transaction).*

### Tóm tắt 4 điều kiện để dùng Actual Serial Execution
1. Mọi transaction phải **nhỏ và cực nhanh** (chỉ 1 transaction chậm sẽ làm nghẽn toàn bộ hệ thống).
2. Tập dữ liệu hoạt động phải **nằm vừa trong RAM**.
3. Lưu lượng ghi đủ nhỏ để **1 nhân CPU** gánh được, hoặc dữ liệu **chia partition** được mà ít phải chạy cross-partition.
4. Giao dịch cross-partition chỉ chiếm tỉ lệ rất nhỏ.

---

## 3. Cách 2: Two-Phase Locking (2PL — Khóa hai pha)

Trong suốt ~30 năm, **Two-Phase Locking (2PL)** (chính xác hơn là *Strong Strict Two-Phase Locking — SS2PL*) là thuật toán thực tế duy nhất cho Serializability.
*(Lưu ý quan trọng: **2PL hoàn toàn khác với 2PC (Two-Phase Commit)** ở [[Ch09 - Consistency and Consensus]]).*

2PL được sử dụng trong mức `serializable` của **MySQL (InnoDB)** và **SQL Server**, và mức `repeatable read` của **IBM DB2**.

### Cơ chế Shared Lock & Exclusive Lock
Khác hoàn toàn với Snapshot Isolation (*"readers never block writers, writers never block readers"*), trong **2PL**:
- **Writer chặn cả Reader và Writer khác; Reader cũng chặn Writer khác!**
- Mỗi object có khóa ở 2 chế độ:
  1. **Shared mode (Khóa chia sẻ):** Nhiều transaction có thể cùng giữ shared lock để đọc song song, nhưng phải chờ nếu có ai đang giữ exclusive lock.
  2. **Exclusive mode (Khóa độc quyền):** Transaction muốn ghi (sửa/xóa) phải giành exclusive lock; không ai khác được giữ bất kỳ khóa nào (kể cả shared) trên object đó.
  3. **Lock upgrade:** Transaction đọc trước rồi ghi sau có thể nâng cấp từ shared lock lên exclusive lock.
- **Ý nghĩa tên "Two-Phase":** Giai đoạn 1 (trong lúc chạy) là giai đoạn **thu thập khóa**; giai đoạn 2 (khi `commit` hoặc `abort`) là giai đoạn **giải phóng toàn bộ khóa** cùng lúc.

### Nhược điểm chí mạng: Hiệu năng & Deadlock
- **Deadlock:** Vì dùng quá nhiều khóa, rất dễ xảy ra tình huống Transaction A chờ khóa của B và B chờ khóa của A. Database tự phát hiện deadlock, `abort` một transaction và bắt ứng dụng `retry`. Tần suất deadlock dưới 2PL cao hơn nhiều so với Read Committed.
- **Độ trễ đuôi (Tail Latency) cực kỳ bất ổn:** Khi có tranh chấp (*contention*), các transaction xếp hàng chờ nhau không có giới hạn thời gian; chỉ cần một transaction chậm hoặc giữ nhiều khóa là cả hệ thống có thể bị khựng lại.

### Chống Phantom bằng Predicate Locks & Index-Range Locks
Để đạt chuẩn Serializable, 2PL bắt buộc phải chặn được **Phantoms** (như bài toán đặt phòng họp):
- **Predicate Locks (Khóa vị từ):** Gắn shared/exclusive lock lên **tất cả các object thỏa mãn một điều kiện tìm kiếm** (ví dụ `WHERE room_id = 123 AND end_time > '2018-01-01 12:00' AND start_time < '2018-01-01 13:00'`) — áp dụng cho **cả những dòng chưa tồn tại** nhưng có thể được `INSERT` trong tương lai! Tuy nhiên, kiểm tra predicate lock quá tốn kém khi có nhiều transaction.
- **Index-Range Locks (Next-Key Locking):** Giải pháp thực tế thay thế Predicate Lock bằng cách **xấp xỉ rộng hơn** và gắn khóa trực tiếp lên các mục trong **index** (ví dụ: khóa toàn bộ entry `room_id = 123` trên index `room_id`, hoặc khóa dải thời gian trên index thời gian).
  - *Tính an toàn:* Khóa rộng hơn tập kết quả thực tế luôn an toàn, chỉ giảm nhẹ mức độ song song nhưng chi phí quản lý cực thấp.
  - *Fallback:* Nếu bảng không có index phù hợp để gắn range lock, database buộc phải **khóa toàn bộ bảng (table-level shared lock)** — an toàn nhưng chặn đứng mọi lệnh ghi vào bảng đó.

---

## 4. Liên kết & Ôn tập
- Trước đó: [[03 - Preventing Lost Updates, Write Skew, and Phantoms]]
- Tiếp theo: [[05 - Serializable Snapshot Isolation (SSI)]]
- Quay lại Mục lục: [[Ch07 - Transactions]] | [[DDIA - Master Index]]
