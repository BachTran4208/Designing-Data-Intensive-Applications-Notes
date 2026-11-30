---
tags:
  - ddia
  - transactions
  - serializability
  - ssi
  - serializable-snapshot-isolation
  - optimistic-concurrency-control
  - mvcc
part: "Part II - Distributed Data"
chapter: "Ch07"
status: complete
aliases:
  - Serializable Snapshot Isolation
  - SSI
  - Optimistic Concurrency Control
related:
  - "[[Ch07 - Transactions]]"
  - "[[02 - Weak Isolation Levels (Read Committed and Snapshot Isolation)]]"
  - "[[04 - Serializability (Actual Serial Execution and Two-Phase Locking)]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 05 - Serializable Snapshot Isolation (SSI)

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Serializable Snapshot Isolation (SSI)** — được mô tả lần đầu năm 2008 (Cahill et al.) — phá vỡ thế lưỡng nan giữa hiệu năng và tính đúng đắn: nó cung cấp **Full Serializability** với mức suy giảm hiệu năng rất nhỏ so với Snapshot Isolation. Thay vì chặn (*block*) bằng khóa như 2PL hay giới hạn 1 nhân CPU như Serial Execution, SSI dùng **kiểm soát đồng thời lạc quan (Optimistic Concurrency Control)** trên nền **MVCC Snapshot Isolation** để phát hiện các xung đột tuần tự hóa tại thời điểm `commit`.

---

## 1. Pessimistic vs. Optimistic Concurrency Control

- **Pessimistic (Bi quan — 2PL & Serial Execution):** Nếu có *bất kỳ nguy cơ nào* xảy ra lỗi, thà đứng chờ còn hơn. **2PL** giống như mutex trong lập trình đa luồng; **Serial Execution** thậm chí là bi quan cực đoan (khóa độc quyền toàn bộ database/partition trong suốt thời gian chạy transaction, bù lại bằng việc chạy cực nhanh trên RAM).
- **Optimistic (Lạc quan — SSI):** Thay vì chặn khi có nguy cơ, cứ cho các transaction chạy tiếp với hy vọng mọi thứ sẽ ổn. Đến lúc `commit`, database mới kiểm tra xem tính cô lập có bị vi phạm không; nếu có, transaction bị **abort** và ứng dụng phải **retry**.
  - *Điểm yếu của OCC:* Nếu tranh chấp (*contention*) quá cao hoặc hệ thống đã chạy sát ngưỡng thông lượng tối đa, tỉ lệ abort và retry tăng vọt sẽ làm hiệu năng tệ hơn.
  - *Điểm mạnh của OCC:* Khi còn dư tải và mức tranh chấp vừa phải (có thể giảm thêm bằng các thao tác nguyên tử giao hoán như tăng counter mà không đọc lại), OCC nhanh hơn hẳn cơ chế bi quan.

**Điểm mới của SSI:** Khác với các thuật toán OCC cổ điển (từ 1979), **SSI xây dựng trực tiếp trên nền Snapshot Isolation (MVCC)** — giữ nguyên lợi thế *"readers never block writers, writers never block readers"* — và chỉ bổ sung thuật toán phát hiện xung đột tuần tự hóa giữa các lệnh ghi. SSI hiện được triển khai trong **PostgreSQL (từ bản 9.1)** cho mức `serializable` và trong **FoundationDB** (hệ thống phân tán đa node).

---

## 2. Quyết định dựa trên Tiền đề Lỗi thời (Outdated Premise)

Nhớ lại mẫu hình chung của **Write Skew** ([[03 - Preventing Lost Updates, Write Skew, and Phantoms]]): một transaction đọc dữ liệu (ví dụ *"hiện có 2 bác sĩ đang trực"*), coi đó là **tiền đề (premise)** để ra quyết định ghi xuống database. Nhưng đến lúc transaction đó `commit`, dữ liệu gốc đã bị transaction khác thay đổi — **tiền đề không còn đúng nữa**.

Vì database không thể biết code ứng dụng dùng kết quả câu `SELECT` vào việc gì, để đảm bảo an toàn tuyệt đối, database phải giả định rằng **mọi thay đổi lên tập kết quả của một truy vấn trước đó đều có thể làm lệnh ghi của transaction trở nên vô hiệu** (tồn tại phụ thuộc nhân quả). SSI phát hiện tiền đề lỗi thời qua **đúng 2 trường hợp**:

### Trường hợp 1: Phát hiện đọc phải phiên bản MVCC cũ (Stale MVCC Read) — Figure 7-10
*(Lệnh ghi chưa commit xảy ra TRƯỚC lệnh đọc của transaction khác).*

![[fig-7-10.png]]
*Figure 7-10: Phát hiện khi một transaction đọc phải giá trị lỗi thời từ MVCC snapshot.*

**Giải thích từng bước theo Figure 7-10:**
1. **Transaction 42** đọc `select count(*) from doctors where on_call = true and shift_id = 1234` -> nhận `2`.
2. **Transaction 42** cập nhật `update doctors set on_call = false where name = 'Alice' and shift_id = 1234` -> nhận `ok` (nhưng **chưa commit**). Trong bảng MVCC lúc này:
   - Dòng cũ `(1234, Alice, true, created_by=1, deleted_by=42)`
   - Dòng mới `(1234, Alice, false, created_by=42, deleted_by=nil)`
3. **Transaction 43** chạy `select count(*) from doctors where on_call = true and shift_id = 1234`. Vì Transaction 42 chưa commit, theo quy tắc MVCC, Transaction 43 **bỏ qua** thay đổi của 42 và vẫn thấy Alice `on_call = true` -> nhận **`2`**. Tuy nhiên, **transaction manager ghi chú lại rằng giá trị này không còn mới nhất nữa** (vì đã bỏ qua lệnh ghi của Tx 42).
4. **Transaction 42** gửi `commit` -> nhận `ok`.
5. **Transaction 43** cập nhật Bob thành `false` (`ok`) và gửi `commit`. Lúc này database kiểm tra thấy lệnh ghi của Tx 42 (mà Tx 43 từng bỏ qua) **nay đã commit** -> tiền đề của Tx 43 đã sai -> **ABORT Transaction 43** và yêu cầu `retry...`.

> [!important] Tại sao không abort Transaction 43 ngay ở bước 3?
> Vì tại thời điểm đọc, database chưa biết Tx 43 là *read-only* hay *read-write* (nếu là *read-only* thì không có rủi ro Write Skew và không cần abort), đồng thời Tx 42 hoàn toàn có thể tự `abort` sau đó. Việc trì hoãn kiểm tra đến lúc `commit` giúp giữ nguyên khả năng chạy các truy vấn phân tích/backup chỉ đọc lâu dài trên Snapshot Isolation mà không bị abort oan.

### Trường hợp 2: Phát hiện lệnh ghi làm ảnh hưởng đến lệnh đọc trước đó — Figure 7-11
*(Lệnh ghi xảy ra SAU lệnh đọc của transaction khác).*

![[fig-7-11.png]]
*Figure 7-11: Trong Serializable Snapshot Isolation, phát hiện khi một transaction sửa đổi dữ liệu mà transaction khác đã đọc trước đó.*

**Giải thích từng bước theo Figure 7-11:**
1. **Transaction 42** và **Transaction 43** cùng chạy `select count(*) from doctors where on_call = true and shift_id = 1234` và cả hai đều nhận về `2`.
2. Database dùng **Index-range locks** trên chỉ mục `doctors.shift_id` (nhưng **không hề block** như 2PL, chỉ đóng vai trò **bẫy dây — *tripwire***) để ghi nhận:
   - Key range `1234`: `read by transaction 42`
   - Key range `1234`: `read by transaction 43`
3. **Transaction 42** chạy `update doctors set on_call = false where name = 'Alice' and shift_id = 1234` (`old: 1234, Alice, true` -> `new: 1234, Alice, false`). Khi cập nhật index `shift_id = 1234`, hệ thống thấy Tx 43 đã đọc dải này nên **gửi thông báo (đánh dấu)** rằng dữ liệu Tx 43 từng đọc đã bị ảnh hưởng (`ok`).
4. **Transaction 43** cũng cập nhật Bob (`ok`), và tương tự hệ thống đánh dấu ảnh hưởng lên Tx 42.
5. **Transaction 42** gửi `commit` trước -> **Thành công (`ok`)**! (Vì lúc 42 commit, lệnh ghi của 43 *chưa* commit).
6. **Transaction 43** gửi `commit` sau -> Hệ thống thấy xung đột từ Tx 42 *đã commit* -> **ABORT Transaction 43** (`retry...`).

*(Thông tin theo dõi đọc trên index chỉ cần giữ tạm cho đến khi transaction và toàn bộ các transaction đồng thời với nó kết thúc thì có thể xóa bỏ).*

---

## 3. Đánh giá Hiệu năng của SSI

- **Độ mịn theo dõi (*Tracking granularity*):** Theo dõi chi tiết từng dòng giảm tỉ lệ abort oan nhưng tốn chi phí ghi chép (*bookkeeping*); theo dõi thô hơn (ví dụ cấp page hoặc table) nhanh hơn nhưng dễ abort oan nhiều hơn. PostgreSQL áp dụng thêm lý thuyết đồ thị xung đột đọc-ghi (*dangerous structures*) để chứng minh một số trường hợp vẫn tuần tự hóa được và giảm tối đa abort không cần thiết.
- **So với Two-Phase Locking (2PL):** Ưu thế vượt trội của SSI là **không bao giờ block** giữa luồng đọc và luồng ghi. Độ trễ truy vấn ổn định, dễ dự đoán hơn hẳn; các truy vấn chỉ đọc chạy hoàn toàn không cần khóa (*lock-free*).
- **So với Actual Serial Execution:** SSI **không bị bó hẹp trong 1 nhân CPU**. Ví dụ **FoundationDB** phân tán bộ phát hiện xung đột tuần tự hóa ra nhiều máy, cho phép transaction đọc/ghi xuyên suốt nhiều partition với thông lượng cực cao.
- **Điều kiện vận hành tối ưu:** Tỉ lệ abort ảnh hưởng trực tiếp tới hiệu năng SSI, nên các transaction *read-write* cần giữ **khá ngắn** (trong khi các transaction *read-only* chạy dài vẫn hoàn toàn ổn). Dù vậy, SSI ít nhạy cảm với transaction chậm hơn hẳn 2PL hay Serial Execution.

---

## 4. Liên kết & Ôn tập
- Trước đó: [[04 - Serializability (Actual Serial Execution and Two-Phase Locking)]]
- Quay lại Mục lục: [[Ch07 - Transactions]] | [[DDIA - Master Index]]
