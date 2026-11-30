---
tags:
  - ddia
  - transactions
  - isolation-levels
  - read-committed
  - snapshot-isolation
  - mvcc
  - repeatable-read
part: "Part II - Distributed Data"
chapter: "Ch07"
status: complete
aliases:
  - Weak Isolation Levels
  - Read Committed
  - Snapshot Isolation
  - MVCC
  - Repeatable Read
  - Read Skew
related:
  - "[[Ch07 - Transactions]]"
  - "[[01 - The Meaning of ACID and Single-Object vs Multi-Object Operations]]"
  - "[[03 - Preventing Lost Updates, Write Skew, and Phantoms]]"
  - "[[03 - B-Trees and Write-Ahead Log]]"
---

# 02 - Weak Isolation Levels (Read Committed and Snapshot Isolation)

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Serializable isolation** loại bỏ mọi race condition nhưng có chi phí hiệu năng đáng kể. Vì vậy, phần lớn các hệ quản trị CSDL mặc định sử dụng các **mức cô lập yếu (weak isolation levels)** như **Read Committed** và **Snapshot Isolation (MVCC)** — chúng ngăn chặn được một số dị thường (*dirty reads*, *dirty writes*, *read skew*) nhưng vẫn để lọt những lỗi đồng thời tinh vi hơn (*lost updates*, *write skew*, *phantoms*).

---

## 1. Bối cảnh: Tại sao các mức cô lập yếu lại phổ biến?

Nếu hai transaction chạm vào các dữ liệu hoàn toàn tách biệt, chúng có thể chạy song song an toàn. Xung đột (*race conditions*) chỉ nảy sinh khi một transaction đọc dữ liệu đang bị transaction khác sửa đổi đồng thời, hoặc cả hai cùng sửa một dữ liệu. Những lỗi này cực kỳ khó phát hiện khi viết test vì chúng chỉ bộc lộ khi "xui xẻo" trùng thời điểm (*nondeterministic timing*).

Trong thực tế, các lỗi do *weak isolation* đã gây ra **thiệt hại tài chính nặng nề** (ví dụ các vụ rút ruột sàn Bitcoin như Poloniex), dẫn đến điều tra kiểm toán tài chính và làm hỏng dữ liệu khách hàng. Lời khuyên cửa miệng *"Hãy dùng ACID database nếu làm hệ thống tài chính!"* thực chất là ngộ nhận, vì **ngay cả các RDBMS chuẩn ACID phổ biến nhất cũng mặc định chạy ở mức cô lập yếu**. Do đó, kỹ sư bắt buộc phải hiểu rõ từng mức cô lập bảo vệ được gì và hổng ở đâu.

---

## 2. Read Committed (Mức cô lập cơ bản nhất)

**Read Committed** là mức mặc định của **Oracle 11g, PostgreSQL, SQL Server 2012, MemSQL** và nhiều hệ thống khác. *(Lưu ý: một số DB có mức yếu hơn nữa là **Read Uncommitted**, chỉ chặn dirty writes chứ không chặn dirty reads).*

Read Committed đưa ra **hai cam kết cốt lõi**:
1. **No dirty reads (Không đọc dữ liệu bẩn):** Khi đọc, bạn chỉ nhìn thấy dữ liệu đã được `commit`.
2. **No dirty writes (Không ghi đè dữ liệu bẩn):** Khi ghi, bạn chỉ ghi đè lên dữ liệu đã được `commit`.

### No Dirty Reads — Figure 7-4
Nếu Transaction A ghi dữ liệu nhưng chưa `commit` hoặc `abort`, Transaction B có đọc thấy giá trị chưa commit đó không? Nếu có, đó là **dirty read**.

![[fig-7-04.png]]
*Figure 7-4: Chống dirty reads: User 2 chỉ nhìn thấy giá trị mới của x sau khi transaction của User 1 đã commit.*

**Giải thích từng bước theo Figure 7-4:**
1. Ban đầu `x = 2`. **User 2** gọi `get x` và nhận về `2`.
2. **User 1** mở transaction, gọi `set x = 3` (nhận `ok`), rồi tiếp tục `set y = 3` (nhận `ok`), nhưng **chưa `commit`**.
3. Trong lúc User 1 chưa commit, **User 2** gọi `get x` lần thứ hai và **vẫn nhận về giá trị cũ `2`** (không thấy giá trị bẩn `3`).
4. **User 1** gửi `commit`.
5. Sau thời điểm commit, **User 2** gọi `get x` lần thứ ba và lúc này mới nhận được giá trị **`3`** (cùng lúc với việc `y = 3` cũng trở nên khả kiến).

Việc ngăn *dirty reads* giải quyết hai vấn đề lớn: (1) tránh thấy trạng thái cập nhật nửa vời (như lỗi email & unread counter ở Figure 7-2), và (2) tránh đọc phải dữ liệu rồi sau đó lại bị rollback (như Figure 7-3).

### No Dirty Writes — Figure 7-5
Nếu Transaction A ghi một giá trị và chưa commit, Transaction B ghi đè lên giá trị chưa commit đó, hiện tượng này gọi là **dirty write**.

![[fig-7-05.png]]
*Figure 7-5: Khi xảy ra dirty writes, các lệnh ghi xung đột từ nhiều transaction khác nhau có thể bị trộn lẫn.*

**Giải thích từng bước theo Figure 7-5 (Ví dụ trang bán xe cũ):**
Việc mua một chiếc xe `id = 1234` cần 2 lệnh ghi: cập nhật người mua trong bảng `Listings` và gửi hóa đơn trong bảng `Invoices`.
1. **Alice** cập nhật `update listings set buyer = 'Alice' where id = 1234` -> `ok`.
2. **Bob** cập nhật đè lên `update listings set buyer = 'Bob' where id = 1234` -> `ok`.
3. **Bob** cập nhật `update invoices set recipient = 'Bob' where listing_id = 1234` -> `ok`, rồi **Bob `commit`**.
4. **Alice** mới chạy tới bước `update invoices set recipient = 'Alice' where listing_id = 1234` -> `ok`, rồi **Alice `commit`**.
5. **Kết quả thảm họa:** Trong bảng `Listings` ghi **`(now buyer = 'Bob')`** (Bob mua được xe), nhưng trong bảng `Invoices` lại ghi **`(now recipient = 'Alice')`** (Alice nhận hóa đơn thanh toán!).

Read Committed ngăn chặn *dirty writes* bằng cách buộc transaction ghi sau phải chờ transaction trước commit/abort xong mới được ghi đè. **Tuy nhiên, Read Committed KHÔNG ngăn được lỗi Lost Update** như ở Figure 7-1 (vì trong Figure 7-1, lệnh ghi thứ hai diễn ra *sau khi* transaction thứ nhất đã commit).

### Cách triển khai Read Committed trong thực tế
- **Chống dirty writes:** Dùng **row-level locks** (khóa mức hàng). Transaction muốn sửa object phải giành được write lock và giữ nó cho đến khi `commit` hoặc `abort`.
- **Chống dirty reads:** Có thể dùng read lock, nhưng cách này **rất tệ về hiệu năng**: một transaction ghi chạy lâu sẽ bắt hàng loạt transaction đọc phải đứng chờ, gây nghẽn dây chuyền. Vì vậy, phần lớn các database (trừ **IBM DB2** và **SQL Server** ở cấu hình `read_committed_snapshot=off`) chọn cách: **lưu song song cả giá trị cũ đã commit và giá trị mới chưa commit**. Mọi transaction khác khi đọc sẽ nhận ngay giá trị cũ mà không bị block.

---

## 3. Snapshot Isolation và Repeatable Read

Dù Read Committed đã chặn dirty reads và dirty writes, nó vẫn để lọt một dị thường phổ biến là **Read Skew (Nonrepeatable Read)**.

### Read Skew — Figure 7-6
Giả sử Alice có $1,000 tiền tiết kiệm chia đều vào 2 tài khoản (`Account 1`: $500, `Account 2`: $500). Một transaction khác đang chuyển $100 từ Account 2 sang Account 1:

![[fig-7-06.png]]
*Figure 7-6: Read skew: Alice quan sát thấy cơ sở dữ liệu ở trạng thái bất nhất.*

**Giải thích từng bước theo Figure 7-6:**
1. Ban đầu `Account 1` có `balance = 500`, `Account 2` có `balance = 500`.
2. **Alice** chạy `select balance from accounts where id = 1` và nhận về **`500`**.
3. Transaction **Transfer** bắt đầu: cộng $100 vào `Account 1` (`now balance = 600`), trừ $100 ở `Account 2` (`now balance = 400`), rồi **`commit`**.
4. **Alice** chạy tiếp `select balance from accounts where id = 2` và nhận về **`400`**.
5. **Hệ quả:** Dưới góc nhìn của Alice, tổng tiền của cô chỉ còn `500 + 400 = $900` — **$100 đã bốc hơi vào hư không!** Dị thường này gọi là **nonrepeatable read** hoặc **read skew** *(chú ý: từ "skew" ở đây nghĩa là lệch thời điểm, khác với "skewed workloads / hot spots" ở Chương 6)*.

Read Skew đặc biệt nguy hiểm trong 2 tình huống không thể "F5 tải lại trang":
- **Backups:** Quá trình sao lưu toàn bộ database lớn kéo dài hàng giờ. Nếu dữ liệu vừa cũ vừa mới bị trộn lẫn, bản backup đó bị hỏng vĩnh viễn khi khôi phục.
- **Analytic queries & Integrity checks:** Các truy vấn quét toàn bảng để thống kê hoặc kiểm tra toàn vẹn dữ liệu sẽ trả về kết quả vô nghĩa nếu nhìn thấy các phần của database ở các mốc thời gian khác nhau.

### Giải pháp: Snapshot Isolation & MVCC
**Snapshot Isolation** (được hỗ trợ bởi PostgreSQL, MySQL InnoDB, Oracle, SQL Server...) giải quyết triệt để Read Skew bằng nguyên tắc: **mỗi transaction chỉ đọc từ một bức ảnh chụp nhất quán (consistent snapshot) tại thời điểm bắt đầu transaction**.

> [!important] Nguyên lý hiệu năng cốt lõi của Snapshot Isolation
> **Readers never block writers, and writers never block readers.** (Luồng đọc không bao giờ chặn luồng ghi, và luồng ghi không bao giờ chặn luồng đọc.)

Để làm được điều này, database phải lưu giữ **nhiều phiên bản đã commit của cùng một object** song song nhau — kỹ thuật mang tên **Multi-Version Concurrency Control (MVCC)**. (Lưu ý: các engine hỗ trợ Snapshot Isolation thường dùng luôn MVCC cho cả mức Read Committed: Read Committed tạo một snapshot mới cho *mỗi câu query*, còn Snapshot Isolation dùng chung một snapshot cho *cả transaction*).

![[fig-7-07.png]]
*Figure 7-7: Triển khai snapshot isolation sử dụng các đối tượng đa phiên bản (MVCC).*

**Giải thích từng bước theo Figure 7-7 (Cơ chế MVCC của PostgreSQL):**
1. Mỗi transaction khi bắt đầu được cấp một **Transaction ID (`txid`)** duy nhất và luôn tăng dần (số nguyên 32-bit, tràn sau ~4 tỷ transaction; tiến trình `vacuum` của PostgreSQL sẽ dọn dẹp để tránh lỗi tràn số).
2. Mỗi hàng có 2 cột ẩn: `created_by` (txid tạo hàng) và `deleted_by` (txid xóa hàng, ban đầu là `nil`). Một lệnh `UPDATE` thực chất được dịch thành **1 lệnh `DELETE` (đánh dấu `deleted_by`) + 1 lệnh `CREATE` (chèn hàng mới)**.
3. Trong hình, **Transaction `txid = 12`** bắt đầu và đọc `Account 1` (`created_by = 3, deleted_by = nil, id = 1, balance = 500`) -> nhận **`500`**.
4. **Transaction `txid = 13`** chạy song song:
   - Cập nhật `Account 1`: bản cũ `balance = 500` bị gắn `deleted_by = 13`; bản mới được tạo với `created_by = 13, deleted_by = nil, id = 1, balance = 600`.
   - Cập nhật `Account 2`: bản cũ `balance = 500` (`created_by = 5`) bị gắn `deleted_by = 13`; bản mới được tạo với `created_by = 13, deleted_by = nil, id = 2, balance = 400`.
   - **`txid = 13` `commit`**.
5. Sau đó, **`txid = 12`** mới đọc `Account 2`: theo quy tắc hiển thị, vì `txid = 13 > 12`, giao dịch `12` **bỏ qua** cả việc xóa bản `$500` lẫn việc tạo bản `$400` của `13`, nên vẫn đọc được **`500`**. Tổng tiền Alice thấy vẫn là `500 + 500 = $1,000` nhất quán!

#### 4 Quy tắc hiển thị (Visibility Rules) của Snapshot Isolation
1. Khi transaction bắt đầu, database ghi lại danh sách các transaction khác đang chạy dở (*in-progress*, chưa commit/abort). Mọi lệnh ghi của chúng đều bị bỏ qua, kể cả khi chúng commit sau đó.
2. Mọi lệnh ghi của các transaction đã `abort` đều bị bỏ qua.
3. Mọi lệnh ghi của các transaction có `txid` lớn hơn (bắt đầu sau) đều bị bỏ qua, bất kể đã commit hay chưa.
4. Mọi lệnh ghi còn lại đều khả kiến (*visible*).

*(Tóm gọn: Một phiên bản object là khả kiến nếu tại thời điểm transaction đọc bắt đầu, transaction tạo ra nó đã commit, và nó chưa bị đánh dấu xóa hoặc transaction xóa nó chưa commit).*

### Indexes hoạt động thế nào với Snapshot Isolation?
- **Cách 1 (PostgreSQL):** Index trỏ tới **tất cả các phiên bản** của một object; khi truy vấn qua index, database tự lọc bỏ các phiên bản không khả kiến với `txid` hiện tại (PostgreSQL có tối ưu tránh cập nhật index nếu các phiên bản nằm vừa trên cùng một page).
- **Cách 2 (CouchDB, Datomic, LMDB):** Dùng **Append-only / Copy-on-Write B-trees**. Khi sửa một trang dữ liệu, hệ thống không ghi đè tại chỗ mà tạo bản sao mới của trang đó cùng toàn bộ các trang cha đi ngược lên tới **root mới** (các trang không đổi giữ nguyên bất biến). Mỗi transaction ghi tạo ra một **B-tree root** mới — chính root đó là một consistent snapshot không cần lọc theo `txid` (nhưng vẫn cần tiến trình nền compaction & garbage collection).

### Sự hỗn loạn về tên gọi: "Repeatable Read"
Chuẩn SQL (1975, dựa trên System R) ra đời *trước khi* Snapshot Isolation được phát minh, nên không có khái niệm Snapshot Isolation mà chỉ có **Repeatable Read** với định nghĩa rất mơ hồ. Kết quả là mỗi hãng gọi một kiểu:
- **PostgreSQL** và **MySQL (InnoDB):** Gọi Snapshot Isolation là **`repeatable read`**.
- **Oracle:** Gọi Snapshot Isolation là **`serializable`**.
- **IBM DB2:** Dùng **`repeatable read`** để chỉ **`serializability`** thực sự!

> [!warning] Cảnh báo thực chiến
> Trên thực tế, **"nobody really knows what repeatable read means"** — bạn bắt buộc phải kiểm tra tài liệu nội bộ của đúng hệ quản trị CSDL mình đang dùng thay vì tin vào tên gọi chuẩn SQL.

---

## 4. Liên kết & Ôn tập
- Trước đó: [[01 - The Meaning of ACID and Single-Object vs Multi-Object Operations]]
- Tiếp theo: [[03 - Preventing Lost Updates, Write Skew, and Phantoms]]
- Quay lại Mục lục: [[Ch07 - Transactions]] | [[DDIA - Master Index]]
