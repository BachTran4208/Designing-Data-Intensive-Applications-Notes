---
tags:
  - ddia
  - storage-engine
  - indexing
  - clustered-index
  - geospatial
  - full-text-search
  - in-memory
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - Secondary Indexes
  - Clustered Index
  - Covering Index
  - R-Tree
  - Levenshtein Automaton
  - In-Memory Databases
related:
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[Ch02 - Data Models and Query Languages]]"
  - "[[02 - SSTables and LSM-Trees]]"
  - "[[03 - B-Trees and Write-Ahead Log]]"
---

# 05 - Specialized Indexes (Clustered, Multi-column, Fuzzy, In-Memory)

> [!important] Core Principle (Nguyên lý cốt lõi)
> Các chỉ mục key-value cơ bản chỉ giải quyết bài toán khóa chính (*primary key*). Để đáp ứng các mô hình dữ liệu và truy vấn phức tạp ngoài thực tế ([[Ch02 - Data Models and Query Languages]]), cơ sở dữ liệu cần tới **Secondary Indexes** (với các chiến lược lưu trữ Heap file, Clustered, Covering), **Multi-column / Multi-dimensional Indexes** (Concatenated, R-Trees), **Fuzzy Indexes** (Levenshtein automata), và cả kiến trúc **In-Memory Databases** — vốn nhanh hơn không phải vì RAM nhanh hơn đĩa, mà vì bỏ qua được chi phí mã hóa dữ liệu xuống đĩa.

---

## 1. Secondary Indexes: Heap File vs. Clustered vs. Covering Index

Các chỉ mục chúng ta xét trước đó đều là *primary key index* — nơi mỗi khóa định danh duy nhất một dòng (trong bảng quan hệ), một document (trong document DB), hoặc một đỉnh (trong graph DB). Trong thực tế, ta rất thường xuyên cần tạo **secondary indexes** (bằng lệnh `CREATE INDEX`) để phục vụ các thao tác `JOIN` hoặc lọc dữ liệu theo các cột khác (chẳng hạn tạo secondary index trên cột `user_id` để gom tất cả các dòng thuộc về cùng một người dùng).

Một secondary index có thể được xây dựng dễ dàng từ B-Tree hoặc LSM-Tree, chỉ khác ở chỗ **key không còn mang tính duy nhất (non-unique)** — có thể có rất nhiều bản ghi mang cùng một giá trị key. Vấn đề này được giải quyết bằng một trong hai cách: hoặc biến giá trị trong index thành một **danh sách các row identifiers** khớp với key đó (giống *postings list* trong full-text index), hoặc biến mỗi key thành duy nhất bằng cách **nối thêm row identifier** vào cuối key.

### Giá trị lưu trong Index: Tham chiếu (Heap File) hay Dữ liệu thật (Clustered Index)?
Key trong index là thứ mà truy vấn tìm kiếm, còn phần *value* đi kèm có thể là một trong hai thứ: bản thân dữ liệu dòng thực tế, hoặc chỉ là một tham chiếu trỏ tới nơi dòng đó được cất giữ.

1. **Heap File (Non-clustered Index):**
   - Trong cách tiếp cận phổ biến này, các dòng dữ liệu thực tế được cất trong một khu vực gọi là **heap file** — nơi lưu dữ liệu không theo bất kỳ thứ tự nào (có thể là append-only, hoặc theo dõi các vùng trống của dòng đã xóa để ghi đè dữ liệu mới vào sau).
   - **Lý do tồn tại:** Tránh việc nhân đôi dữ liệu khi một bảng có nhiều secondary indexes. Mọi index chỉ cần lưu một con trỏ nhẹ trỏ tới vị trí trong heap file, còn dữ liệu gốc chỉ nằm ở đúng một nơi duy nhất.
   - **Cơ chế cập nhật & Điểm gãy:** Khi cập nhật một giá trị mà không đổi key, heap file khá hiệu quả nếu kích thước giá trị mới **nhỏ hơn hoặc bằng** giá trị cũ (ghi đè tại chỗ). Nhưng nếu giá trị mới **lớn hơn** chỗ cũ, bản ghi buộc phải chuyển sang một vùng trống mới trong heap file. Lúc này, hệ thống hoặc phải cập nhật lại toàn bộ các index để trỏ sang vị trí mới, hoặc để lại một **forwarding pointer** tại vị trí heap cũ để chuyển hướng.
2. **Clustered Index:**
   - Trong một số hệ thống, bước nhảy phụ (*extra hop*) từ index sang heap file gây suy giảm hiệu năng đọc quá lớn. Giải pháp là lưu **trực tiếp toàn bộ dòng dữ liệu bên trong chính cấu trúc index** — gọi là **clustered index**.
   - Ví dụ: Trong storage engine **InnoDB** của **MySQL**, khóa chính (*primary key*) của bảng **luôn là một clustered index**, và mọi secondary index sẽ lưu tham chiếu trỏ tới khóa chính (chứ không trỏ tới vị trí heap file). Trong **SQL Server**, bạn có thể chỉ định tối đa một clustered index cho mỗi bảng.
3. **Covering Index (Index with Included Columns):**
   - Là giải pháp dung hòa giữa clustered index (lưu toàn bộ dòng) và non-clustered index (chỉ lưu con trỏ). Một **covering index** lưu trữ thêm **một vài cột được chọn lọc** của bảng ngay bên trong index. Nhờ vậy, một số truy vấn có thể được trả lời hoàn toàn chỉ bằng cách đọc index mà không cần chạm tới heap file (lúc đó ta nói *index covers the query*).

> [!warning] Đánh đổi của Clustered & Covering Index
> Giống như mọi hình thức nhân đôi dữ liệu khác, clustered và covering index giúp tăng tốc độ đọc đáng kể, nhưng chúng tiêu tốn thêm dung lượng lưu trữ và làm chậm các thao tác ghi. Quan trọng hơn, cơ sở dữ liệu phải bỏ thêm nhiều công sức để đảm bảo các ràng buộc giao dịch (**transactional guarantees**), tránh việc ứng dụng nhìn thấy dữ liệu không nhất quán do các bản sao bị lệch pha nhau.

---

## 2. Multi-column & Multi-dimensional Indexes

Các chỉ mục đơn cột chỉ ánh xạ một key duy nhất tới một giá trị, hoàn toàn bất lực khi truy vấn cần lọc đồng thời trên nhiều cột của bảng hoặc nhiều trường trong document.

### 2.1 Concatenated Index (Index ghép)
Loại chỉ mục đa cột phổ biến nhất là **concatenated index**, đơn giản là ghép nhiều trường lại thành một key duy nhất bằng cách nối cột này vào sau cột kia theo một thứ tự cố định trong định nghĩa index. Nó hoạt động giống hệt một cuốn danh bạ điện thoại bằng giấy thời xưa — lập chỉ mục từ `(lastname, firstname)` sang số điện thoại. Nhờ thứ tự sắp xếp từ điển này, index tìm rất nhanh tất cả những người có họ cụ thể, hoặc cặp họ-tên cụ thể; **nhưng nó hoàn toàn vô dụng nếu bạn muốn tìm tất cả những người có cùng tên (`firstname`)** mà không biết họ.

### 2.2 Multi-dimensional Indexes (Geospatial & Multi-attribute)
Xét bài toán tìm kiếm nhà hàng trên bản đồ: khi người dùng kéo bản đồ tới một vùng chữ nhật, website cần thực hiện truy vấn dải 2 chiều (*two-dimensional range query*):

```sql
SELECT * FROM restaurants
WHERE latitude  > 51.4946 AND latitude  < 51.5079
  AND longitude > -0.1162 AND longitude < -0.1004;
```

Một cây B-Tree hoặc LSM-Tree tiêu chuẩn không thể trả lời hiệu quả truy vấn này: nó chỉ có thể lọc cho bạn tất cả các nhà hàng trong một dải vĩ độ (nhưng trải dài khắp mọi kinh độ trên Trái Đất), hoặc tất cả các nhà hàng trong một dải kinh độ (nhưng kéo dài từ Bắc Cực xuống Nam Cực), chứ không thể thu hẹp đồng thời cả hai chiều.

- **Giải pháp 1 (Space-filling curve):** Chuyển đổi tọa độ 2 chiều thành một con số 1 chiều duy nhất bằng thuật toán *space-filling curve*, sau đó dùng lại chỉ mục B-Tree thông thường.
- **Giải pháp 2 (R-Trees):** Phổ biến hơn cả là dùng các chỉ mục không gian chuyên dụng như **R-Trees**. Ví dụ, **PostGIS** triển khai chỉ mục địa lý dưới dạng R-Trees thông qua cơ chế *Generalized Search Tree (GiST)* của **PostgreSQL**.
- **Ứng dụng ngoài bản đồ:** Chỉ mục đa chiều không chỉ dành cho tọa độ địa lý. Trên một trang thương mại điện tử, bạn có thể dựng chỉ mục 3 chiều `(red, green, blue)` để tìm sản phẩm theo dải màu sắc; hoặc trong kho dữ liệu thời tiết, dùng chỉ mục 2 chiều `(date, temperature)` để tìm nhanh mọi bản ghi trong năm 2013 có nhiệt độ từ $25^\circ\text{C}$ đến $30^\circ\text{C}$ (thay vì phải quét toàn bộ năm 2013 rồi mới lọc nhiệt độ). Kỹ thuật này được sử dụng trong hệ thống **HyperDex**.

---

## 3. Full-Text Search và Fuzzy Indexes

Tất cả các chỉ mục ở trên đều giả định bạn có dữ liệu chính xác và muốn tìm kiếm khớp chính xác hoặc theo dải sắp xếp. Chúng không cho phép tìm kiếm các từ gần đúng (*fuzzy querying*), ví dụ khi người dùng gõ sai chính tả.

Các công cụ tìm kiếm toàn văn (*full-text search*) thường cho phép mở rộng một từ khóa tìm kiếm sang cả từ đồng nghĩa, bỏ qua các biến thể ngữ pháp, tìm các từ xuất hiện gần nhau trong cùng tài liệu, và xử lý lỗi chính tả trong một khoảng cách chỉnh sửa (**edit distance** — ví dụ *edit distance = 1* nghĩa là thêm, bớt hoặc thay thế đúng 1 ký tự).

- **Cơ chế của Apache Lucene:** Như đã đề cập ở [[02 - SSTables and LSM-Trees]], **Lucene** dùng cấu trúc giống SSTable để lưu *term dictionary*. Cấu trúc này cần một in-memory index nhỏ để biết offset của từ khóa trong file đã sắp xếp. Nhưng trong khi LevelDB dùng *sparse index* lưu một vài key đại diện, **Lucene lại dùng một Finite State Automaton (máy trạng thái hữu hạn) trên các ký tự của key**, có hình dạng tương tự cây **Trie**. Máy trạng thái này có thể được biến đổi thành **Levenshtein automaton**, cho phép tìm kiếm cực nhanh mọi từ nằm trong một *edit distance* cho trước.

---

## 4. Giải mã sự thật về In-Memory Databases

Mọi cấu trúc dữ liệu từ đầu chương đến giờ đều là câu trả lời cho các hạn chế vật lý của ổ đĩa. So với RAM, đĩa cứng rất cồng kềnh để thao tác: dù là HDD hay SSD, dữ liệu đều phải được bố trí cẩn thận mới đạt được hiệu năng đọc/ghi tốt. Ta chấp nhận sự phiền phức đó vì đĩa có hai lợi thế truyền thống: **bền vững (durable)** khi mất điện và **chi phí trên mỗi GB rẻ hơn RAM**.

Khi RAM ngày càng rẻ đi, lập luận về chi phí bị xói mòn: rất nhiều tập dữ liệu ngày nay hoàn toàn có thể nằm gọn trong RAM (hoặc phân tán trên RAM của nhiều máy). Điều này dẫn tới sự ra đời của các **In-memory databases**:
- **Chỉ dùng làm Cache:** Như **Memcached**, nơi việc mất dữ liệu khi máy khởi động lại là hoàn toàn chấp nhận được.
- **Hướng tới Durability:** Các hệ thống như **VoltDB**, **MemSQL**, **Oracle TimesTen** (mô hình quan hệ), **RAMCloud** (key-value mã nguồn mở dùng log-structured cả trong RAM lẫn trên đĩa), hay **Redis** và **Couchbase** (cung cấp *weak durability* bằng cách ghi đĩa bất đồng bộ). Chúng đạt được độ bền bằng phần cứng đặc biệt (RAM có pin dự phòng), ghi append-only log thay đổi xuống đĩa, ghi snapshot định kỳ xuống đĩa, hoặc sao chép trạng thái RAM sang máy khác. Khi restart, chúng nạp lại trạng thái từ đĩa hoặc qua mạng từ replica. *Dù có ghi ra đĩa, chúng vẫn là in-memory database vì đĩa chỉ đóng vai trò log dự phòng cho durability và tiện sao lưu/kiểm tra, còn mọi truy vấn đọc đều được phục vụ 100% từ RAM.*

> [!important] Sự thật phản trực giác: Tại sao In-Memory Databases lại nhanh?
> Lợi thế hiệu năng của in-memory databases **KHÔNG PHẢI** đến từ việc chúng không cần đọc từ đĩa! Thực tế, một storage engine dựa trên đĩa (như PostgreSQL) nếu có đủ RAM cũng chẳng bao giờ phải đọc từ đĩa vật lý, bởi **hệ điều hành luôn tự động cache các disk block hay dùng vào RAM (OS filesystem cache)**.
>
> **Nguyên nhân thực sự:** In-memory databases nhanh hơn vì chúng **tránh được hoàn toàn chi phí mã hóa (encode/decode) các cấu trúc dữ liệu trong bộ nhớ sang một định dạng nhị phân để ghi xuống đĩa**.

Ngoài tốc độ, in-memory databases còn dễ dàng cung cấp các **mô hình dữ liệu khó triển khai trên chỉ mục đĩa** — ví dụ **Redis** cung cấp giao diện giống database cho các cấu trúc như *priority queues* hay *sets* rất gọn nhẹ vì mọi thứ đều nằm trong RAM.

Để vượt qua giới hạn dung lượng RAM mà không mang trở lại gánh nặng của kiến trúc đĩa, các nghiên cứu gần đây đề xuất kỹ thuật **anti-caching**: đẩy những dữ liệu ít được truy cập gần đây nhất (*least recently used*) từ RAM xuống đĩa và nạp lại khi có truy vấn tới. Cơ chế này giống *virtual memory / swap* của hệ điều hành, nhưng database quản lý thông minh hơn vì thao tác ở mức **từng bản ghi (individual records)** thay vì cả trang nhớ (*memory pages*) — dù vậy, các chỉ mục (*indexes*) vẫn bắt buộc phải nằm trọn trong RAM (tương tự Bitcask). Ngoài ra, sự phổ biến của bộ nhớ không bay hơi (**Non-Volatile Memory — NVM**) trong tương lai hứa hẹn sẽ tiếp tục thay đổi thiết kế storage engine.
