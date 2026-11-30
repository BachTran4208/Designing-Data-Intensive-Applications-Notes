---
tags:
  - ddia
  - storage-engine
  - log-structured
  - sstable
  - lsm-tree
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - SSTables
  - LSM-Trees
  - Log-Structured Merge-Tree
related:
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[01 - Hash Indexes and Bitcask]]"
  - "[[03 - B-Trees and Write-Ahead Log]]"
  - "[[04 - LSM-Trees vs B-Trees Trade-offs]]"
---

# 02 - SSTables and LSM-Trees

> [!important] Core Principle (Nguyên lý cốt lõi)
> **SSTable (Sorted String Table)** giữ nguyên triết lý ghi nối tuần tự của log-structured storage nhưng áp đặt thêm một ràng buộc đơn giản: **các cặp key-value trong mỗi segment phải được sắp xếp theo thứ tự của key**. Khi kết hợp SSTables trên đĩa với một cây cân bằng trong RAM (**Memtable**) và tiến trình hợp nhất nền (**Compaction**), ta có kiến trúc **LSM-Tree (Log-Structured Merge-Tree)** — giải quyết triệt để bài toán tràn RAM lẫn bài toán **range queries** của Hash Index.

---

## 1. Bối cảnh & Bài toán: Vượt qua giới hạn của Hash Index

Trong [[01 - Hash Indexes and Bitcask]], các cặp `key-value` nằm trong file segment theo đúng thứ tự thời gian mà chúng được ghi vào, và ta phải giữ toàn bộ key trong một hash map trên RAM. Điều này khiến hệ thống bất lực khi tập key lớn hơn RAM và không thể chạy các truy vấn theo dải (*range queries*).

Nếu chúng ta thay đổi định dạng của các file segment trên đĩa với một yêu cầu duy nhất: **chuỗi các cặp `key-value` bên trong mỗi segment phải được sắp xếp theo key** (và mỗi key chỉ xuất hiện tối đa một lần trong mỗi merged segment), định dạng file mới này được gọi là **Sorted String Table**, viết tắt là **SSTable**. Thoạt nghe, yêu cầu sắp xếp này có vẻ phá vỡ khả năng ghi tuần tự (vì các lệnh ghi đến theo thứ tự key ngẫu nhiên), nhưng bằng cách tận dụng bộ nhớ RAM làm bộ đệm trung gian, SSTables mang lại ba lợi thế khổng lồ so với log segments dùng hash index:

### 3 Lợi thế đột phá của SSTables
1. **Gộp segment (Merging) đơn giản và hiệu quả ngay cả khi file lớn hơn RAM:** Thuật toán gộp nhiều SSTable giống hệt thuật toán **mergesort**. Bạn mở song song các file đầu vào, đọc con trỏ tại key đầu tiên của mỗi file, chọn key nhỏ nhất theo thứ tự sắp xếp để ghi ra file đầu ra, rồi dịch con trỏ của file đó lên và lặp lại. Nếu cùng một key xuất hiện ở nhiều segment đầu vào, vì mỗi segment đại diện cho dữ liệu được ghi trong một khoảng thời gian liên tiếp, nên toàn bộ dữ liệu ở segment mới hơn chắc chắn có độ ưu tiên cao hơn segment cũ hơn. Do đó, ta chỉ cần giữ lại giá trị từ segment **mới nhất** và vứt bỏ các giá trị cũ. Kết quả thu được là một file SSTable mới vẫn được sắp xếp gọn gàng theo key.

Quá trình gộp các SSTable theo thứ tự từ điển được minh họa chi tiết trong Figure 3-4:

![[fig-3-04.png]]
*Figure 3-4: Gộp nhiều SSTable segments, chỉ giữ lại giá trị mới nhất cho mỗi key.*

**Giải thích từng bước theo Figure 3-4:**
- Đầu vào gồm 3 file đã được sắp xếp theo thứ tự bảng chữ cái: **Segment 1** (cũ nhất), **Segment 2**, và **Segment 3** (mới nhất).
- Tiến trình **Compaction and merging process** (`+`) quét song song đầu các file để xuất ra **Merged 1, 2, 3**:
  - `handbag: 8786` chỉ có ở Segment 1 nên được giữ nguyên; `handcuffs: 2729` chỉ có ở Segment 2 nên được chép sang kế tiếp.
  - Key `handful` xuất hiện ở cả 3 segment (`40308` ở Segment 1, `42307` ở Segment 2, `44662` ở Segment 3) $\rightarrow$ chỉ giữ lại `handful: 44662` từ Segment 3 mới nhất. Tương tự, `handicap: 70836`, `handiwork: 45521`, và `handprinted: 33632` đều lấy từ Segment 3; còn `handkerchief: 20952` lấy từ Segment 2 (mới hơn `16324` của Segment 1).

2. **Không còn phải giữ toàn bộ keys trong RAM (Sparse Index) & Nén theo block (Block Compression):** Hãy tưởng tượng bạn đang tìm key `handiwork` trong một SSTable nhưng không biết byte offset chính xác của nó. Nếu bạn có một index nhỏ trong RAM biết được offset của `handbag` và `handsome`, thì nhờ dữ liệu đã được sắp xếp, bạn biết chắc chắn `handiwork` (nếu tồn tại) bắt buộc phải nằm giữa `handbag` và `handsome`. Bạn chỉ cần `seek` thẳng tới offset của `handbag` trên đĩa và quét tuần tự một đoạn ngắn cho tới khi thấy `handiwork` (hoặc vượt qua nó). Vì việc quét tuần tự vài kilobyte trên đĩa diễn ra cực nhanh, **in-memory index lúc này chỉ cần là một sparse index** (chỉ mục thưa): lưu đúng 1 key đại diện cho mỗi vài kilobyte dữ liệu trên đĩa là quá đủ. *(Lưu ý: nếu mọi key và value đều có kích thước cố định, ta thậm chí có thể dùng binary search trực tiếp trên file mà không cần index; nhưng thực tế độ dài key/value luôn biến thiên nên vẫn cần sparse index để biết ranh giới bắt đầu của từng bản ghi).*
3. **Nén theo block:** Vì mọi thao tác đọc dù sao cũng phải quét qua một đoạn gồm nhiều cặp `key-value` kề nhau trong dải cần tìm, ta có thể gom nhóm các bản ghi đó thành một **block** rồi **nén (compress)** block đó trước khi ghi xuống đĩa. Mỗi entry trong sparse in-memory index lúc này chỉ cần trỏ tới vị trí bắt đầu của một compressed block. Cách làm này vừa tiết kiệm đáng kể dung lượng lưu trữ trên đĩa, vừa giảm lượng băng thông I/O cần truyền tải khi đọc.

Cơ chế kết hợp **Sparse Index** trong RAM và **Compressible Block** trên đĩa được minh họa ở Figure 3-5:

![[fig-3-05.png]]
*Figure 3-5: Một SSTable trên đĩa kết hợp với chỉ mục thưa (sparse index) trong bộ nhớ.*

**Giải thích từng bước theo Figure 3-5:**
- Bên trái là **Sparse index in memory** chỉ lưu một vài mốc `key | byte offset`: `hammock -> 100491`, `handbag -> 102134`, `handsome -> 104667`, `hangout -> 106812`.
- Bên phải là **Sorted segment file (SSTable) on disk**. Các bản ghi từ `handbag: 8786` đến `handprinted: 33632` (gồm 9 cặp key-value) được gom thành một **compressible block** (vùng tô xám), và entry `handbag: 102134` trong RAM trỏ thẳng tới đầu block nén này. Khi cần tìm `handiwork`, engine tra RAM thấy `handbag (102134) < handiwork < handsome (104667)`, nên chỉ cần đọc đúng block bắt đầu tại byte `102134`, giải nén và quét qua 4 bản ghi để thấy `handiwork: 45521`.

---

## 2. Cơ chế hoạt động chi tiết (Under the Hood): Memtable, WAL & Flush

Câu hỏi kỹ thuật cốt lõi là: *Làm sao để dữ liệu đầu vào vốn đến theo thứ tự ngẫu nhiên lại được sắp xếp thành SSTable trên đĩa mà không cần ghi ngẫu nhiên?*

Câu trả lời nằm ở sự phân tách giữa RAM và đĩa: việc duy trì một cấu trúc có thứ tự trên đĩa rất khó và chậm (như B-Tree), nhưng **duy trì thứ tự trong RAM lại cực kỳ dễ dàng** bằng các cấu trúc cây cân bằng kinh điển như **Red-Black tree** hoặc **AVL tree**. Với các cấu trúc này, bạn có thể chèn key vào theo bất kỳ thứ tự nào và đọc ngược chúng ra theo đúng thứ tự đã sắp xếp.

```mermaid
flowchart TB
    subgraph WritePath ["Luồng Ghi (Write Path)"]
        W["Client Write (Key, Val)"] --> WAL["1. Append vào WAL trên đĩa<br/>(Unsorted log - Chống mất Memtable khi crash)"]
        W --> Mem["2. Chèn vào Memtable<br/>(Red-Black / AVL Tree trong RAM)"]
        Mem -->|"Vượt ngưỡng (vài MB)"| Imm["Đóng băng thành Immutable Memtable<br/>(Mở Memtable mới nhận write tiếp)"]
        Imm -->|"Flush tuần tự (đã sắp xếp sẵn)"| L0["SSTable Segment mới trên đĩa"]
        L0 -.->|"Xóa bỏ file WAL cũ tương ứng"| WAL
    end

    subgraph ReadPath ["Luồng Đọc (Read Path)"]
        R["Client Read (Key)"] --> BF{"Bloom Filter<br/>(Key có thể tồn tại?)"}
        BF -->|"Chắc chắn KHÔNG"| NotFound["Trả về Not Found<br/>(0 Disk I/O)"]
        BF -->|"Có thể có"| CheckMem["1. Tìm trong Memtable (RAM)"]
        CheckMem -->|"Không thấy"| CheckS1["2. Tìm trong SSTable mới nhất<br/>(Sparse Index + Giải nén Block + Scan)"]
        CheckS1 -->|"Không thấy"| CheckSn["3. Lùi dần về các SSTable cũ hơn"]
    end

    subgraph Background ["Background Compaction"]
        L0 --> Compact["Mergesort & Compact các SSTables<br/>(Giữ bản mới nhất, xóa Tombstone)"]
        Compact --> Merged["SSTables đã tối ưu"]
    end
```

### Diễn giải chi tiết từng luồng xử lý
- **Luồng Ghi (Write Path) & Vai trò của WAL:** Khi có một lệnh ghi đi tới, hệ thống thêm cặp `key-value` đó vào cây cân bằng trong RAM gọi là **memtable**. Khi kích thước memtable vượt qua một ngưỡng định sẵn (thường khoảng vài megabyte), nó được ghi tuần tự xuống đĩa dưới dạng một file **SSTable** mới — thao tác này cực kỳ hiệu quả vì cây trong RAM đã giữ sẵn thứ tự sắp xếp. Trong lúc SSTable đang được ghi ra đĩa, các lệnh ghi mới từ client vẫn tiếp tục đi vào một **memtable mới** mà không bị nghẽn.
  - *Điểm gãy khi Crash:* Nếu database bị mất điện đột ngột, toàn bộ dữ liệu mới nhất đang nằm trong memtable (chưa kịp flush xuống đĩa) sẽ bị mất sạch. Để khắc phục, mọi lệnh ghi đều được **nối thêm ngay lập tức vào một file log riêng trên đĩa (WAL)** trước hoặc song song với việc ghi vào memtable. File log này không cần sắp xếp thứ tự vì mục đích duy nhất của nó là dựng lại memtable sau một sự cố crash. Mỗi khi memtable được flush thành công xuống thành một SSTable, file log tương ứng của memtable đó có thể bị xóa bỏ.
- **Luồng Đọc (Read Path):** Khi nhận yêu cầu đọc một key, storage engine tìm kiếm theo thứ tự thời gian từ mới nhất đến cũ nhất: đầu tiên kiểm tra trong **memtable** hiện tại (trong RAM); nếu không có thì tra sparse index của file **SSTable mới nhất** trên đĩa, nhảy tới compressed block tương ứng, giải nén và quét tìm key; nếu vẫn chưa thấy thì tiếp tục lùi sang SSTable cũ hơn kế tiếp cho đến khi tìm thấy.
- **Dọn dẹp nền (Background Compaction):** Định kỳ, một tiến trình nền chạy thuật toán mergesort để gộp các file SSTable lại với nhau, loại bỏ các giá trị đã bị ghi đè và dọn sạch các bản ghi xóa (**tombstones**).

---

## 3. Tối ưu hóa hiệu năng & Các chiến lược Compaction

Thuật toán trên chính là kiến trúc lõi của **Log-Structured Merge-Tree (LSM-Tree)** (do Patrick O'Neil và cộng sự đặt tên năm 1996, phát triển từ ý tưởng log-structured filesystems). Để LSM-Tree đạt hiệu năng cao trong môi trường thực tế, hai tối ưu hóa quan trọng sau thường được áp dụng:

> [!warning] Điểm nghẽn hiệu năng khi đọc Key KHÔNG tồn tại & Giải pháp Bloom Filter
> Nếu một ứng dụng truy vấn một key **không hề tồn tại** trong cơ sở dữ liệu, thuật toán LSM-Tree cơ bản sẽ phải kiểm tra memtable, rồi lần lượt đọc từ đĩa từng SSTable một kéo dài mãi về tận segment cũ nhất trước khi dám kết luận rằng key không tồn tại. Điều này gây lãng phí disk I/O khủng khiếp.
>
> **Giải pháp:** Các storage engine bổ sung thêm **Bloom filters** — một cấu trúc dữ liệu xác suất siêu tiết kiệm bộ nhớ nằm trong RAM để ước lượng tập hợp các key có mặt trong database/SSTable. Bloom filter có thể khẳng định chắc chắn 100% một key *không tồn tại* (không bao giờ có *false negative*), giúp engine chặn đứng ngay lập tức các lần đọc đĩa vô ích.

### Size-Tiered Compaction vs. Leveled Compaction
Cách xác định thứ tự và thời điểm gộp các SSTable ảnh hưởng trực tiếp tới tốc độ ghi và dung lượng đĩa:

| Chiến lược | Cơ chế vận hành | Hệ thống tiêu biểu | Đánh đổi (Trade-off) |
| :--- | :--- | :--- | :--- |
| **Size-Tiered Compaction** | Các SSTable mới, kích thước nhỏ được gộp dần với nhau thành các SSTable cũ hơn, kích thước lớn hơn theo từng tầng kích thước tăng dần. | **Apache HBase**, **Apache Cassandra** (tùy chọn mặc định cho một số workload) | Giảm tổng lượng I/O phải ghi lại (tốt cho write-heavy), nhưng đòi hỏi lượng không gian đĩa trống tạm thời rất lớn khi merge (*space amplification* cao). |
| **Leveled Compaction** | Dải key được chia nhỏ thành các SSTable kích thước đều nhau phân bổ qua các tầng (**Level** 0, 1, 2...). Trừ L0, trong mỗi level các SSTable không có dải key chồng lấn lên nhau. Dữ liệu cũ được đẩy dần xuống level sâu hơn một cách tịnh tiến (*incremental*). | **LevelDB**, **RocksDB**, **Apache Cassandra** (tùy chọn) | Tiêu tốn ít dung lượng đĩa hơn nhiều, giảm đọc thừa (*read amplification* thấp hơn); nhưng phải ghi lại dữ liệu qua nhiều tầng hơn (*write amplification* cao hơn). |

---

## 4. Đánh đổi & Ứng dụng thực tế

Nhờ lưu trữ dữ liệu theo thứ tự sắp xếp và chỉ thực hiện ghi tuần tự xuống đĩa, LSM-Tree hoạt động ổn định ngay cả khi tập dữ liệu lớn hơn rất nhiều lần so với dung lượng RAM, hỗ trợ **range queries** hiệu quả và đạt **thông lượng ghi (write throughput) cực cao**. Tuy nhiên, như phân tích sâu hơn trong [[04 - LSM-Trees vs B-Trees Trade-offs]], việc kiểm tra nhiều tầng SSTable khiến thao tác đọc thường chậm hơn B-Tree và tiến trình compaction nền có thể gây ra hiện tượng *compaction stall*.

**Các hệ thống tiêu biểu trong thực tế:**
- **LevelDB** và **RocksDB:** Các thư viện key-value storage engine dạng nhúng (*embedded*), được thiết kế để gắn trực tiếp vào ứng dụng hoặc làm nền cho các hệ thống lớn hơn (ví dụ RocksDB dùng trong CockroachDB, TiKV, MyRocks; LevelDB có thể dùng trong Riak thay thế cho Bitcask).
- **Apache Cassandra** và **Apache HBase:** Hai hệ thống NoSQL phân tán lấy cảm hứng trực tiếp từ bài báo **Google Bigtable** (cũng là nơi khai sinh thuật ngữ *SSTable* và *memtable*).
- **Apache Lucene** (lõi tìm kiếm toàn văn của **Elasticsearch** và **Solr**): Cũng sử dụng cấu trúc tương tự SSTable để lưu *term dictionary* (ánh xạ một từ khóa sang *postings list* — danh sách ID các tài liệu chứa từ đó) và thực hiện merge segment trong nền.
