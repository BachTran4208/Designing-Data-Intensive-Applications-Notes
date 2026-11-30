---
tags:
  - ddia
  - transactions
  - lost-updates
  - write-skew
  - phantoms
  - concurrency
part: "Part II - Distributed Data"
chapter: "Ch07"
status: complete
aliases:
  - Lost Updates
  - Write Skew
  - Phantom Reads
  - Materializing Conflicts
related:
  - "[[Ch07 - Transactions]]"
  - "[[02 - Weak Isolation Levels (Read Committed and Snapshot Isolation)]]"
  - "[[04 - Serializability (Actual Serial Execution and Two-Phase Locking)]]"
  - "[[05 - Serializable Snapshot Isolation (SSI)]]"
  - "[[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]"
---

# 03 - Preventing Lost Updates, Write Skew, and Phantoms

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Read Committed** và **Snapshot Isolation** chủ yếu giải quyết việc transaction *đọc* thấy gì khi có transaction khác đang ghi. Khi hai transaction **cùng ghi đồng thời**, hai loại race condition nguy hiểm hơn sẽ xuất hiện: **Lost Updates** (ghi đè mất cập nhật trên *cùng một* object) và **Write Skew / Phantoms** (hai transaction đọc chung một tiền đề rồi cập nhật lên *hai object khác nhau* làm vỡ bất biến hệ thống).

---

## 1. Lost Updates (Mất cập nhật trong chu trình Read-Modify-Write)

Lỗi **Lost Update** xảy ra khi ứng dụng thực hiện chu trình **read-modify-write** (đọc một giá trị, tính toán giá trị mới, rồi ghi đè lại vào database) như minh họa ở Figure 7-1 trong [[01 - The Meaning of ACID and Single-Object vs Multi-Object Operations]]. Nếu hai transaction chạy song song, lệnh ghi sau sẽ **vô tình xóa sổ (*clobber*)** thay đổi của lệnh ghi trước. Ba tình huống phổ biến nhất:
1. Tăng bộ đếm (*counter*) hoặc cập nhật số dư tài khoản.
2. Sửa cục bộ một giá trị phức tạp (ví dụ: đọc cả JSON document, thêm 1 phần tử vào list, rồi ghi lại toàn bộ JSON).
3. Hai người cùng sửa một trang Wiki và gửi toàn bộ nội dung trang lên server ghi đè lẫn nhau.

### 5 Kỹ thuật chống Lost Updates

#### 1. Atomic Write Operations (Thao tác ghi nguyên tử)
Nếu logic có thể biểu diễn bằng lệnh cập nhật nguyên tử tích hợp sẵn, đây luôn là giải pháp tốt nhất:
```sql
UPDATE counters SET value = value + 1 WHERE key = 'foo';
```
- **Hệ thống hỗ trợ:** Hầu hết RDBMS, **MongoDB** (sửa cục bộ JSON document), **Redis** (sửa priority queue...).
- **Cơ chế bên dưới:** Thường lấy **exclusive lock** trên object ngay khi đọc cho đến khi cập nhật xong (kỹ thuật gọi là **cursor stability**), hoặc ép mọi thao tác nguyên tử chạy trên **một thread duy nhất**.
- **Cạm bẫy ORM:** Các framework ORM rất dễ khiến lập trình viên vô tình viết code *read-modify-write* ở tầng ứng dụng thay vì dùng lệnh atomic của database.

#### 2. Explicit Locking (Khóa tường minh với `SELECT ... FOR UPDATE`)
Khi logic nghiệp vụ quá phức tạp để viết thành một câu SQL nguyên tử (ví dụ: game nhiều người chơi cần kiểm tra luật di chuyển quân cờ trước khi cập nhật), ứng dụng phải khóa tường minh các dòng sắp sửa:
```sql
BEGIN TRANSACTION;
SELECT * FROM figures
  WHERE name = 'robot' AND game_id = 222
  FOR UPDATE;
-- Kiểm tra nước đi hợp lệ trong code ứng dụng, sau đó cập nhật:
UPDATE figures SET position = 'c4' WHERE id = 1234;
COMMIT;
```
- `FOR UPDATE` buộc database gắn khóa lên mọi dòng trả về; transaction khác muốn đọc/ghi cùng dòng phải chờ. **Nhược điểm:** Rất dễ quên gắn khóa ở một nhánh code nào đó và tạo ra race condition.

#### 3. Automatically Detecting Lost Updates (Tự động phát hiện dưới Snapshot Isolation)
Thay vì chặn tuần tự bằng lock, database cho phép các chu trình read-modify-write chạy song song; nếu phát hiện có lost update, transaction manager sẽ **abort** một transaction và bắt nó thử lại (*retry*).
- **Hỗ trợ sẵn:** **PostgreSQL (`repeatable read`)**, **Oracle (`serializable`)**, và **SQL Server (`snapshot`)**.
- **KHÔNG hỗ trợ:** **MySQL / InnoDB (`repeatable read`)** **không** tự động phát hiện lost updates! (Vì vậy một số tác giả cho rằng InnoDB không thực sự đạt chuẩn Snapshot Isolation).

#### 4. Compare-and-Set (CAS)
Trong các hệ thống không có transaction đầy đủ, ta có thể dùng lệnh CAS — chỉ cho phép ghi nếu giá trị chưa bị ai sửa kể từ lúc đọc:
```sql
-- An toàn hay không còn tùy vào cách triển khai của database!
UPDATE wiki_pages SET content = 'new content'
  WHERE id = 1234 AND content = 'old content';
```
> [!warning] Cạm bẫy của Compare-and-Set
> Nếu database cho phép mệnh đề `WHERE` đọc từ một **old snapshot** (thay vì dữ liệu mới nhất hiện tại), câu lệnh CAS này **không ngăn được lost update**! Luôn kiểm tra kỹ hành vi của database trước khi tin dùng CAS.

#### 5. Giải quyết xung đột trên hệ thống Replicated (Multi-Leader & Leaderless)
Khóa và CAS đều giả định có **một bản sao duy nhất mới nhất** (*single up-to-date copy*). Trong **multi-leader** hoặc **leaderless replication** (xem [[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]), ghi đồng thời xảy ra trên nhiều node nên lock/CAS không áp dụng được. Giải pháp là:
- Giữ lại các phiên bản xung đột (**siblings**) và gộp bằng code ứng dụng hoặc cấu trúc dữ liệu đặc biệt.
- Dùng các phép toán **giao hoán (*commutative*)** như tăng counter hoặc thêm phần tử vào tập hợp (ví dụ **Riak 2.0 datatypes** / CRDTs).
- **Tránh LWW (Last Write Wins):** Mặc định của nhiều DB phân tán nhưng cực kỳ dễ gây mất dữ liệu (*lost updates*).

---

## 2. Write Skew và Phantoms (Lệch ghi và Bóng ma)

### Bài toán Bác sĩ trực cấp cứu — Figure 7-8
Một bệnh viện quy định: **luôn phải có ít nhất 1 bác sĩ trực cấp cứu (`on_call = true`)** trong một ca (`shift_id = 1234`). Bác sĩ chỉ được phép xin nghỉ nếu vẫn còn ít nhất 1 đồng nghiệp khác đang trực. Hiện tại **Alice** và **Bob** cùng trực (`Carol` đang nghỉ). Không may, cả hai cùng bị ốm và bấm nút xin nghỉ **cùng một lúc**:

![[fig-7-08.png]]
*Figure 7-8: Ví dụ về write skew gây ra lỗi logic trong ứng dụng.*

**Giải thích từng bước theo Figure 7-8 (dưới Snapshot Isolation):**
1. Ban đầu bảng `doctors` có: `Alice: true`, `Bob: true`, `Carol: false`.
2. **Alice** và **Bob** cùng `begin transaction` và cùng chạy:
   `currently_on_call = (select count(*) from doctors where on_call = true and shift_id = 1234)`
   Vì chạy dưới Snapshot Isolation, **cả hai đều nhận được `Now currently_on_call = 2`**.
3. **Alice** kiểm tra `if (currently_on_call >= 2)` (đúng!), nên chạy `update doctors set on_call = false where name = 'Alice' and shift_id = 1234`.
4. **Bob** cũng kiểm tra `if (currently_on_call >= 2)` (đúng!), nên chạy `update doctors set on_call = false where name = 'Bob' and shift_id = 1234`.
5. Cả hai cùng `commit transaction`.
6. **Kết quả thảm họa:** Bảng cuối cùng là `Alice: false`, `Bob: false`, `Carol: false` — **không còn một bác sĩ nào trực ca 1234!**

### Bản chất của Write Skew
Hiện tượng này gọi là **Write Skew**. Nó **không phải dirty write** và cũng **không phải lost update**, vì Alice chỉ sửa dòng của Alice, Bob chỉ sửa dòng của Bob (**hai object hoàn toàn khác nhau**).
- Có thể xem **Write Skew là dạng tổng quát hóa của Lost Update**: hai transaction đọc chung một tập dữ liệu, sau đó sửa các dữ liệu khác nhau (nếu sửa *cùng* một object thì gọi là dirty write hoặc lost update).
- **Atomic single-object operations** vô dụng vì liên quan nhiều dòng.
- **Tự động phát hiện lost update** (trên PostgreSQL `repeatable read`, Oracle `serializable`, SQL Server `snapshot`) **KHÔNG phát hiện được Write Skew!**
- **Ràng buộc đa đối tượng:** Hầu hết DB không hỗ trợ sẵn ràng buộc kiểm tra chéo nhiều dòng (trừ khi dùng triggers hoặc materialized views).
- **Cách vá tạm dưới Snapshot Isolation:** Dùng `SELECT * FROM doctors WHERE on_call = true AND shift_id = 1234 FOR UPDATE` để khóa tất cả các dòng bác sĩ đang trực trước khi cập nhật.

### 4 Ví dụ kinh điển khác của Write Skew
1. **Đặt phòng họp (Meeting room booking):** Kiểm tra không có lịch trùng cho `room_id = 123` từ `2015-01-01 12:00` đến `13:00` (`SELECT COUNT(*) ...`), thấy bằng `0` rồi `INSERT` lịch mới. Hai người đặt cùng lúc đều thấy `0` và cùng `INSERT` -> trùng phòng!
2. **Game nhiều người chơi:** Khóa quân cờ giúp 2 người không cùng di chuyển 1 quân, nhưng không ngăn được 2 người di chuyển **2 quân khác nhau vào cùng 1 ô**.
3. **Đăng ký Username duy nhất:** Hai người cùng `SELECT` kiểm tra username chưa tồn tại rồi cùng `INSERT` (may mắn là trường hợp này giải quyết gọn bằng **`UNIQUE` constraint**).
4. **Chống tiêu quá số dư (Double-spending):** Chèn một khoản chi tạm tính, tính `SUM` toàn bộ các khoản xem còn dương không. Hai khoản chi song song đều thấy số dư dương và cùng commit -> âm tài khoản!

### Phantoms (Bóng ma) và Giới hạn của `SELECT FOR UPDATE`
Cả 4 ví dụ trên (và bài toán bác sĩ) đều tuân theo cùng một mẫu 3 bước:
1. Chạy `SELECT` kiểm tra điều kiện tiên quyết (*search condition*).
2. Dựa trên kết quả `SELECT`, code ứng dụng quyết định có thực hiện tiếp hay không.
3. Thực hiện `INSERT` / `UPDATE` / `DELETE` — **làm thay đổi chính điều kiện tiên quyết ở bước 1**.

Ở bài toán bác sĩ, dòng bị sửa ở bước 3 *nằm sẵn trong kết quả `SELECT` ở bước 1*, nên `SELECT FOR UPDATE` khóa được. Nhưng ở 4 ví dụ còn lại (đặt phòng họp, đăng ký username, kiểm tra ô cờ trống...), bước 1 **kiểm tra sự VẮNG MẶT của dữ liệu** (trả về 0 dòng!). Vì không có dòng nào trả về, **`SELECT FOR UPDATE` không có gì để gắn khóa cả!**

Hiệu ứng khi lệnh ghi của một transaction làm thay đổi kết quả câu truy vấn tìm kiếm của một transaction khác được gọi là **Phantom (bóng ma)**. Snapshot Isolation ngăn được phantom trong các truy vấn *chỉ đọc*, nhưng trong các transaction *đọc-ghi* thì phantom gây ra Write Skew cực kỳ hóc búa.

### Materializing Conflicts (Vật chất hóa xung đột — Giải pháp bất đắc dĩ)
Nếu vấn đề của Phantom là không có dòng nào để gắn khóa, ta có thể **tạo sẵn các dòng nhân tạo để làm điểm gắn khóa**:
- Ví dụ với đặt phòng họp: tạo sẵn một bảng chứa mọi tổ hợp `(room_id, time_slot 15 phút)` cho 6 tháng tới. Khi muốn đặt phòng, transaction dùng `SELECT ... FOR UPDATE` khóa các dòng tương ứng với phòng và khung giờ đó trước khi kiểm tra và `INSERT` vào bảng `bookings`.
- **Đánh giá:** Kỹ thuật này làm rò rỉ cơ chế kiểm soát đồng thời vào mô hình dữ liệu ứng dụng, rất xấu và dễ sai sót — chỉ nên dùng làm **phương án cuối cùng**; giải pháp đúng đắn nhất là sử dụng **Serializable Isolation** ([[04 - Serializability (Actual Serial Execution and Two-Phase Locking)]] và [[05 - Serializable Snapshot Isolation (SSI)]]).

---

## 3. Liên kết & Ôn tập
- Trước đó: [[02 - Weak Isolation Levels (Read Committed and Snapshot Isolation)]]
- Tiếp theo: [[04 - Serializability (Actual Serial Execution and Two-Phase Locking)]]
- Quay lại Mục lục: [[Ch07 - Transactions]] | [[DDIA - Master Index]]
