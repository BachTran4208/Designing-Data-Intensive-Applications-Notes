---
tags:
  - ddia
  - moc
  - storage-engine
  - indexing
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - Chapter 3
  - Storage and Retrieval
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch01 - Reliable, Scalable, Maintainable]]"
  - "[[Ch02 - Data Models and Query Languages]]"
---

# Chapter 3: Storage and Retrieval

> [!important] Bức tranh toàn cảnh (The Big Picture)
> Về bản chất, một cơ sở dữ liệu chỉ cần làm 2 việc: **lưu trữ dữ liệu** khi được ghi và **truy xuất lại dữ liệu** khi được hỏi. Nhưng để tối ưu hiệu năng cho từng loại workload thực tế, kiến trúc Storage Engine phân tách rõ rệt theo 2 trục chính:
> 1. **Hai trường phái Storage Engine (cho OLTP):**
>    - **Log-structured storage engines** (như Bitcask, SSTables/LSM-Trees): Chỉ cho phép nối thêm (**append-only**) vào các file phân đoạn (segments) và hợp nhất/nén nền (compaction & merging). Tối ưu cho ghi tuần tự (sequential writes).
>    - **Page-oriented storage engines** (như B-Trees): Chia đĩa thành các **page** kích thước cố định (thường 4 KB) và ghi đè tại chỗ (**update-in-place**). Tối ưu cho đọc ngẫu nhiên ổn định và ngữ nghĩa giao dịch chặt chẽ.
> 2. **Phân tách Workload: OLTP vs. OLAP:**
>    - **OLTP (Online Transaction Processing):** Truy vấn tương tác độ trễ thấp, đọc/ghi số lượng nhỏ bản ghi thông qua index.
>    - **OLAP (Online Analytic Processing):** Quét khối lượng lớn bản ghi (hàng triệu/tỷ dòng), chỉ đọc một vài cột để tính toán tổng hợp (aggregation) — đòi hỏi kiến trúc **Data Warehouse** và **Column-Oriented Storage**.

---

## Nguyên lý đánh đổi cốt lõi của Index
- **Index** là một cấu trúc dữ liệu phụ trợ được dẫn xuất từ dữ liệu gốc (primary data), đóng vai trò như biển chỉ đường giúp tìm kiếm nhanh thay vì quét toàn bộ ($O(n)$).
- **Quy luật vàng:** *Mọi index được thêm vào đều tăng tốc độ đọc (reads), nhưng làm chậm tốc độ ghi (writes)* — vì mỗi lần ghi dữ liệu mới, tất cả các index liên quan đều phải được cập nhật đồng bộ.

---

## Danh sách 8 Note chuyên sâu của Chương 3

### Phần 1: Indexing & Storage Engines (Phase 1 — Đã hoàn thành)
1. [[01 - Hash Indexes and Bitcask]]
   *Append-only log, in-memory hash map (byte offset), segment compaction & merging, tombstone, crash recovery via snapshots, single writer thread, và giới hạn với range queries.*
2. [[02 - SSTables and LSM-Trees]]
   *Sorted String Tables, Memtable (Red-Black/AVL tree), WAL bảo vệ memtable, Size-tiered vs. Leveled compaction, Bloom filters & sparse index.*
3. [[03 - B-Trees and Write-Ahead Log]]
   *Fixed-size pages (4 KB), branching factor, update-in-place, node splitting, Write-Ahead Log (WAL / redo log), latches, Copy-on-Write (LMDB) & key abbreviation.*
4. [[04 - LSM-Trees vs B-Trees Trade-offs]]
   *Phân tích Write/Read/Space amplification, Sequential vs. Random I/O (HDD vs. SSD), compaction stall & tail latency, lock attachment.*
5. [[05 - Specialized Indexes (Clustered, Multi-column, Fuzzy, In-Memory)]]
   *Heap file vs. Clustered index vs. Covering index, Concatenated index vs. R-trees, Levenshtein automata & Trie (Lucene), sự thật về In-memory databases (Redis, VoltDB, anti-caching).*

### Phần 2: Analytics & Columnar Storage (Phase 2 — Đã hoàn thành)
6. [[06 - OLTP vs OLAP and Data Warehousing]]
   *So sánh OLTP vs. OLAP (disk seek vs. disk bandwidth), Data Warehouse, quy trình ETL, Star Schema vs. Snowflake Schema (Fact & Dimension tables).*
7. [[07 - Column-Oriented Storage and Compression]]
   *Columnar layout (Parquet, ORC, Vertica), Bitmap encoding & Run-Length Encoding (RLE), Vectorized processing trên CPU L1 cache, Sort Order, và luồng ghi LSM-to-Column.*
8. [[08 - Materialized Views and Data Cubes]]
   *Virtual View vs. Materialized View, Data Cubes (OLAP Cubes) đa chiều, tốc độ $O(1)$ và đánh đổi về tính linh hoạt.*

---

## Tổng kết Chương 3 (Chapter Summary — Theo mạch sách DDIA)

Trong chương này, chúng ta đã đi sâu xuống tầng lõi để tìm hiểu cách các cơ sở dữ liệu thực sự xử lý việc lưu trữ (*storage*) và truy xuất (*retrieval*): chuyện gì xảy ra khi bạn đưa dữ liệu cho database, và database làm gì để tìm lại được dữ liệu đó khi bạn hỏi sau này?

### 1. Hai thái cực Workload: OLTP vs. OLAP
Ở cấp độ tổng quan nhất, các storage engine chia làm hai nhóm lớn tùy theo đặc tính truy cập ([[06 - OLTP vs OLAP and Data Warehousing]]):
- **Hệ thống OLTP (Transaction Processing):** Thường hướng trực tiếp tới người dùng cuối, nên phải gánh lưu lượng yêu cầu (request volume) khổng lồ. Để chịu được tải này, mỗi truy vấn thường chỉ chạm vào một số lượng nhỏ bản ghi. Ứng dụng yêu cầu bản ghi thông qua một loại key nào đó, và storage engine dùng **index** để định vị dữ liệu. Điểm nghẽn chính ở đây thường là **disk seek time** (thời gian tìm kiếm trên đĩa).
- **Hệ thống OLAP & Data Warehouses (Analytics):** Chủ yếu phục vụ các chuyên viên phân tích kinh doanh (*business analysts*), ít được biết đến hơn vì không trực diện với người dùng cuối. Chúng xử lý số lượng truy vấn ít hơn nhiều so với OLTP, nhưng mỗi truy vấn lại cực kỳ nặng nề — đòi hỏi quét hàng triệu bản ghi trong thời gian ngắn. Điểm nghẽn ở đây không phải seek time mà là **disk bandwidth** (băng thông đọc đĩa), và **column-oriented storage** ([[07 - Column-Oriented Storage and Compression]]) là giải pháp ngày càng phổ biến cho loại workload này.

### 2. Hai trường phái Storage Engine cho OLTP
Ở phía OLTP, ta đã chứng kiến sự đối đầu và bổ trợ của hai trường phái thiết kế kinh điển ([[04 - LSM-Trees vs B-Trees Trade-offs]]):
- **Trường phái Log-Structured:** Chỉ cho phép nối thêm vào file (*append-only*) và xóa các file lỗi thời, tuyệt đối không bao giờ sửa đổi một file đã được ghi xuống đĩa. Đại diện gồm **Bitcask** ([[01 - Hash Indexes and Bitcask]]), **SSTables & LSM-Trees** ([[02 - SSTables and LSM-Trees]]), cùng các hệ thống như LevelDB, RocksDB, Cassandra, HBase và Lucene. Đây là hướng tiếp cận tương đối mới mẻ; ý tưởng cốt lõi của nó là biến đổi một cách có hệ thống các lệnh ghi ngẫu nhiên thành **ghi tuần tự (sequential writes)** trên đĩa, giúp đạt thông lượng ghi cao hơn hẳn nhờ đặc tính vật lý của cả ổ HDD lẫn SSD.
- **Trường phái Update-in-Place:** Coi ổ đĩa như một tập hợp các trang (*pages*) kích thước cố định có thể ghi đè tại chỗ. **B-Tree** ([[03 - B-Trees and Write-Ahead Log]]) là đại diện lớn nhất của triết lý này, được sử dụng trong mọi cơ sở dữ liệu quan hệ lớn và rất nhiều hệ thống phi quan hệ.

Khép lại bức tranh OLTP là chuyến khảo sát qua các cấu trúc chỉ mục chuyên biệt hơn — secondary indexes, clustered/covering indexes, chỉ mục đa chiều (R-Trees), tìm kiếm mờ (Levenshtein automata) — và các **in-memory databases** được tối ưu để giữ toàn bộ dữ liệu trong RAM ([[05 - Specialized Indexes (Clustered, Multi-column, Fuzzy, In-Memory)]]).

### 3. Tại sao Analytics không dùng Index kiểu OLTP?
Khi chuyển sang kiến trúc Data Warehouse, ta thấy rõ lý do tại sao tải công việc phân tích lại khác xa OLTP: một khi truy vấn đòi hỏi quét tuần tự qua một số lượng dòng khổng lồ, **các chỉ mục (indexes) trở nên kém hiệu quả và ít liên quan hơn nhiều**. Thay vào đó, yếu tố quyết định là phải **mã hóa và nén dữ liệu thật cô đặc** (như Bitmap encoding và RLE trên nền lưu trữ theo cột) để giảm tối đa lượng dữ liệu phải đọc từ đĩa lên, kết hợp với các cấu trúc tổng hợp tính trước như [[08 - Materialized Views and Data Cubes]] khi cần tăng tốc các báo cáo cố định.

### 4. Ý nghĩa thực tiễn cho kỹ sư phần mềm
Khi đã trang bị những hiểu biết về cơ chế nội tại (*internals*) của storage engine như trên, bạn — với tư cách là một nhà phát triển ứng dụng — sẽ ở vị thế vững vàng hơn hẳn để chọn đúng công cụ phù hợp nhất cho bài toán của mình. Nếu cần tinh chỉnh các tham số cấu hình (*tuning parameters*) của một cơ sở dữ liệu, sự thấu hiểu này giúp bạn hình dung được việc tăng hay giảm một giá trị sẽ tác động ra sao tới bộ nhớ và ổ đĩa. Dù một chương sách không thể biến bạn thành chuyên gia tinh chỉnh mọi storage engine, nó đã trang bị đủ vốn từ vựng và mô hình tư duy nền tảng để bạn đọc hiểu tài liệu kỹ thuật của bất kỳ cơ sở dữ liệu nào bạn lựa chọn.

