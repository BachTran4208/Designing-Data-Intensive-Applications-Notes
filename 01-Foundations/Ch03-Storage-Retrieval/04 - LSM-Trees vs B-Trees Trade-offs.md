---
tags:
  - ddia
  - storage-engine
  - lsm-tree
  - b-tree
  - trade-offs
  - performance
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - LSM vs B-Tree
  - Write Amplification
  - Compaction Stall
related:
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[02 - SSTables and LSM-Trees]]"
  - "[[03 - B-Trees and Write-Ahead Log]]"
  - "[[Ch01 - Reliable, Scalable, Maintainable]]"
  - "[[Ch07 - Transactions]]"
---

# 04 - LSM-Trees vs B-Trees Trade-offs

> [!important] Core Principle (Nguyên lý cốt lõi)
> Mặc dù các triển khai **B-Tree** thường trưởng thành và lâu đời hơn, **LSM-Tree** ngày càng thu hút sự chú ý nhờ đặc tính hiệu năng nổi bật. Theo quy tắc kinh nghiệm (*rule of thumb*): **LSM-Trees thường nhanh hơn cho thao tác ghi (writes), trong khi B-Trees được đánh giá là nhanh hơn và ổn định hơn cho thao tác đọc (reads)**. Tuy nhiên, kết quả benchmark luôn phụ thuộc rất nhạy cảm vào chi tiết workload thực tế — bạn bắt buộc phải kiểm thử trên chính workload của mình để đưa ra kết luận chính xác.

---

## 1. Tại sao Đọc trên LSM-Tree thường chậm hơn B-Tree?

Lý do cốt lõi khiến **đọc (reads)** trên LSM-Tree thường chậm hơn nằm ở việc một truy vấn có thể phải kiểm tra **nhiều cấu trúc dữ liệu khác nhau** (memtable trong RAM, rồi lần lượt các file SSTable ở các giai đoạn compaction khác nhau trên đĩa) trước khi tìm thấy key hoặc xác nhận key không tồn tại (dù có Bloom filters hỗ trợ). Trong khi đó, với [[03 - B-Trees and Write-Ahead Log|B-Tree]], mỗi key chỉ nằm tại một vị trí duy nhất trên một cây cân bằng có độ sâu cố định (3–4 tầng), giúp số lần đọc đĩa ổn định và trực tiếp hơn.

---

## 2. Ưu thế của LSM-Trees: Write Amplification, Sequential I/O & Space

### 2.1 Write Amplification (Khuếch đại ghi)
Hiện tượng **một lần ghi vào cơ sở dữ liệu dẫn đến nhiều lần ghi vật lý xuống đĩa** trong suốt vòng đời của dữ liệu được gọi là **write amplification**. Đây là yếu tố sống còn vì hai lý do: thứ nhất, trên ổ **SSD**, các chip flash chỉ có thể bị xóa và ghi đè một số lần giới hạn trước khi bị hao mòn và hỏng hoàn toàn (*wear-out*); thứ hai, trong các ứng dụng ghi nhiều (*write-heavy*), nút thắt hiệu năng chính là tốc độ tối đa mà hệ thống có thể ghi xuống đĩa — write amplification càng cao thì số lượng lệnh ghi mỗi giây (writes/sec) mà hệ thống gánh được trong cùng một băng thông đĩa càng giảm.

- **B-Tree chịu Write Amplification nặng nề:** Một chỉ mục B-Tree bắt buộc phải ghi mỗi mẩu dữ liệu **ít nhất hai lần**: một lần vào **Write-Ahead Log (WAL)** và một lần vào chính **page của cây** (và còn ghi thêm nhiều lần nữa khi xảy ra *page split*). Không chỉ vậy, dù bạn chỉ sửa vài byte trong một bản ghi, B-Tree vẫn phải chịu chi phí ghi lại **toàn bộ cả một page 4 KB**. Một số storage engine thậm chí còn ghi đè cùng một page tới hai lần (ví dụ kỹ thuật *double-write buffer*) để tránh tình trạng page bị cập nhật dở dang nếu mất điện đột ngột.
- **LSM-Tree có lợi thế về Write Amplification & Sequential Writes:** Các chỉ mục log-structured cũng phải ghi lại dữ liệu nhiều lần do quá trình compaction và merging các SSTable lặp đi lặp lại. Tuy nhiên, tùy thuộc vào cấu hình và workload, LSM-Tree thường có **write amplification thấp hơn** B-Tree, và quan trọng hơn là nó **ghi tuần tự (sequentially)** các file SSTable nén chặt thay vì phải nhảy cóc ghi đè rải rác nhiều page trên cây.

### 2.2 Tác động trên HDD vs. SSD
Trên ổ đĩa từ quay (**HDD**), ghi tuần tự (LSM-Tree) nhanh hơn gấp bội so với ghi ngẫu nhiên (B-Tree) vì không mất thời gian di chuyển đầu đọc cơ học. Trên ổ thể rắn (**SSD**), firmware bên trong SSD (Flash Translation Layer) tự dùng một thuật toán log-structured để biến các lệnh random write thành sequential write trên chip nhớ vật lý, nên sự khác biệt về pattern ghi ít gay gắt hơn. Dẫu vậy, việc có **write amplification thấp hơn** và **giảm phân mảnh** ở LSM-Tree vẫn là lợi thế lớn trên SSD: biểu diễn dữ liệu cô đặc hơn giúp phục vụ được nhiều yêu cầu đọc và ghi hơn trong cùng một giới hạn băng thông I/O.

### 2.3 Space Amplification & Phân mảnh (Fragmentation)
LSM-Tree có thể nén dữ liệu tốt hơn và thường tạo ra các file trên đĩa nhỏ gọn hơn nhiều so với B-Tree. Nguyên nhân là B-Tree luôn để lại một lượng dung lượng đĩa không sử dụng do **phân mảnh (fragmentation)**: khi một page bị tách (split) hoặc khi một dòng mới không vừa vào khoảng trống còn lại của một page, phần không gian dư đó bị bỏ phí. Vì LSM-Tree không dựa trên page cố định và định kỳ viết lại hoàn toàn các SSTable để loại bỏ phân mảnh, nó có chi phí lưu trữ dư thừa (*storage overhead / space amplification*) thấp hơn hẳn — đặc biệt khi sử dụng chiến lược **Leveled compaction**.

---

## 3. Mặt trái của LSM-Trees: Compaction Stall, Tail Latency & Write Starvation

> [!warning] Điểm nghẽn hiệu năng 1: Compaction Stall & Tail Latency (`[[Ch01 - Reliable, Scalable, Maintainable]]`)
> Nhược điểm lớn của lưu trữ log-structured là **tiến trình compaction chạy ngầm đôi khi xung đột trực tiếp với hiệu năng của các lệnh đọc và ghi đang diễn ra**. Dù các storage engine luôn cố gắng thực hiện compaction một cách tịnh tiến (*incrementally*) để không làm gián đoạn truy cập đồng thời, tài nguyên đĩa cứng là hữu hạn. Một truy vấn từ người dùng hoàn toàn có thể bị kẹt lại để chờ đĩa hoàn tất một thao tác compaction nặng nề.
>
> Hệ quả: Mức độ ảnh hưởng lên thông lượng trung bình (*throughput*) và thời gian phản hồi trung bình (*average response time*) thường khá nhỏ; **nhưng ở các phân vị cao (high percentiles như p99, p999 — tail latency), thời gian phản hồi của LSM-Tree đôi khi tăng vọt rất cao**, trong khi B-Tree cho độ trễ ổn định và dễ dự đoán hơn nhiều.

> [!warning] Điểm nghẽn hiệu năng 2: Compaction không theo kịp tốc độ ghi
> Một rủi ro khác của compaction xuất hiện khi thông lượng ghi rất cao: **băng thông ghi hữu hạn của đĩa phải chia sẻ giữa luồng ghi ban đầu (ghi WAL và flush memtable xuống đĩa) với các luồng compaction chạy nền**. Khi ghi vào một database còn trống, toàn bộ băng thông đĩa được dùng cho việc ghi mới; nhưng database càng phình to, lượng băng thông cần thiết để compact các tầng dữ liệu cũ càng lớn.
>
> Nếu tốc độ ghi quá cao và compaction không được cấu hình cẩn thận, compaction sẽ bị tụt hậu. Thông thường, **các storage engine dựa trên SSTable không tự động bóp băng thông (throttle) tốc độ ghi đầu vào** ngay cả khi compaction không theo kịp. Hậu quả là số lượng segment chưa được gộp trên đĩa cứ thế tăng mãi cho đến khi **cạn sạch dung lượng đĩa**, đồng thời tốc độ đọc cũng suy giảm thê thảm vì phải dò qua quá nhiều file segment. Bạn bắt buộc phải thiết lập hệ thống giám sát (*explicit monitoring*) để phát hiện sớm tình trạng này.

---

## 4. Lợi thế Giao dịch (Transactional Semantics) của B-Tree

Một ưu điểm mang tính quyết định giúp B-Tree vẫn bám rễ sâu trong kiến trúc cơ sở dữ liệu quan hệ là **mỗi key chỉ tồn tại tại duy nhất một nơi trong chỉ mục**, trong khi một storage engine log-structured có thể chứa nhiều bản sao của cùng một key nằm rải rác ở các segment khác nhau.

Đặc tính "duy nhất một nơi" này khiến B-Tree cực kỳ hấp dẫn đối với các cơ sở dữ liệu cần cung cấp ngữ nghĩa giao dịch chặt chẽ (*strong transactional semantics*): trong nhiều RDBMS, cơ chế cô lập giao dịch (*transaction isolation*) được triển khai bằng cách đặt khóa lên các dải key (*range locks*), và trên cấu trúc cây B-Tree, những chiếc khóa đó có thể được **gắn trực tiếp lên các nút của cây** (sẽ phân tích sâu ở [[Ch07 - Transactions]]).

---

## 5. Bảng tổng hợp so sánh & Hệ thống tiêu biểu

| Tiêu chí kỹ thuật | LSM-Trees (Log-Structured) | B-Trees (Page-Oriented) |
| :--- | :--- | :--- |
| **Đơn vị lưu trữ vật lý** | Variable-size segments (vài MB trở lên) | Fixed-size pages (truyền thống 4 KB) |
| **Cơ chế ghi đĩa** | Append-only (WAL) + Flush tuần tự + Compaction nền | Update-in-place (ghi đè page tại chỗ + WAL) |
| **Write Amplification** | Thấp hơn (nhờ ghi tuần tự các SSTable nén chặt) | Cao (ghi ít nhất 2 lần: WAL + cả page 4 KB + page split) |
| **Tốc độ Ghi (Writes)** | **Rất cao** (tối ưu cho write-heavy) | Thấp hơn |
| **Tốc độ Đọc (Reads)** | Chậm hơn (phải dò Memtable + nhiều tầng SSTable) | **Nhanh & ổn định** ($O(\log n)$, key nằm tại 1 chỗ duy nhất) |
| **Tail Latency (p99/p999)** | Dễ tăng vọt bất thường do **Compaction Stall** | **Ổn định, dễ dự đoán** |
| **Space Amplification** | **Thấp** (không phân mảnh page, nén tốt — nhất là Leveled) | Cao hơn do **Page Fragmentation** |
| **Kiểm soát đồng thời & Lock** | Dễ cho reader/writer (immutable segments), khó gắn range lock | Cần **latches** bảo vệ cây, nhưng **dễ gắn range locks** cho ACID |
| **Hệ thống tiêu biểu** | **RocksDB, LevelDB, Apache Cassandra, HBase**, InfluxDB | **PostgreSQL, MySQL (InnoDB), SQL Server, Oracle**, LMDB |
