---
tags:
  - ddia
  - partitioning
  - sharding
  - key-range
  - hash-partitioning
  - hot-spot
part: "Part II - Distributed Data"
chapter: "Ch06"
status: complete
aliases:
  - Partitioning of Key-Value Data
  - Key Range Partitioning
  - Hash Partitioning
  - Consistent Hashing
  - Hot Spots and Skew
related:
  - "[[Ch06 - Partitioning]]"
  - "[[02 - Partitioning and Secondary Indexes]]"
  - "[[03 - Rebalancing Partitions]]"
  - "[[01 - Leaders and Followers (Single-Leader Replication)]]"
  - "[[02 - SSTables and LSM-Trees]]"
---

# 01 - Partitioning of Key-Value Data (Key Range vs. Hash)

> [!important] Core Principle (Nguyên lý cốt lõi)
> Khi tập dữ liệu quá lớn hoặc thông lượng truy vấn vượt quá khả năng của một máy đơn lẻ, ta phải chia nhỏ dữ liệu thành các **partitions** (còn gọi là *sharding*). Mục tiêu tối thượng của partitioning là **dàn đều dữ liệu và tải truy vấn (read/write) qua các node** trong cụm *shared-nothing*, tránh hiện tượng **skew** (lệch tải) và **hot spot** (điểm nóng quá tải). Hai chiến lược nền tảng là **Key Range Partitioning** (hỗ trợ tốt *range query* nhưng dễ tạo *hot spot*) và **Hash Partitioning** (dàn đều tải nhưng đánh mất thứ tự sắp xếp).

---

## 1. Bối cảnh: Tại sao cần Partitioning & Kết hợp với Replication

Trong [[Ch05 - Replication]], ta đã tìm hiểu **replication** — việc lưu nhiều bản sao giống nhau của cùng một dữ liệu trên nhiều node khác nhau. Tuy nhiên, nếu tập dữ liệu khổng lồ hoặc lưu lượng ghi/đọc quá cao vượt ngưỡng một máy đơn, chỉ dùng replication là chưa đủ: ta bắt buộc phải chia nhỏ dữ liệu thành các phân mảnh (**partitions**).

> [!note] Thuật ngữ giữa các hệ thống (Terminological Confusion)
> Khái niệm **partition** trong DDIA được gọi bằng nhiều tên khác nhau tùy hệ thống:
> - **Shard:** MongoDB, Elasticsearch, SolrCloud
> - **Region:** HBase
> - **Tablet:** Bigtable
> - **vnode (virtual node):** Cassandra, Riak
> - **vBucket:** Couchbase
> *(Lưu ý: Partitioning dữ liệu hoàn toàn không liên quan đến **network partition / netsplit** — lỗi đứt mạng giữa các node sẽ học ở [[Ch08 - The Trouble with Distributed Systems]]).*

Thông thường, mỗi bản ghi (record, row hoặc document) thuộc về **chính xác một partition**. Về bản chất, mỗi partition hoạt động như một cơ sở dữ liệu thu nhỏ độc lập. Khi triển khai trên cụm **shared-nothing**, mỗi node chứa một hoặc nhiều partitions, giúp phân tán dung lượng đĩa và tải CPU ra nhiều máy:
- Các truy vấn chạm tới một partition có thể thực thi độc lập trên node chứa nó, giúp **mở rộng thông lượng tuyến tính** bằng cách thêm node.
- Các hệ thống tiên phong từ thập niên 1980 như **Teradata** và **Tandem NonStop SQL**, cùng các hệ thống **NoSQL** và kho dữ liệu trên **Hadoop** hiện đại đều dựa trên nền tảng này.

### Kết hợp Partitioning và Replication
Trong thực tế, **partitioning** luôn đi kèm với **replication** để đảm bảo khả năng chịu lỗi (*fault tolerance*): mỗi bản ghi chỉ thuộc một partition, nhưng mỗi partition lại được sao chép lên nhiều node khác nhau. Nếu dùng mô hình **Single-Leader Replication** ([[01 - Leaders and Followers (Single-Leader Replication)]]), kiến trúc kết hợp sẽ có dạng như **Figure 6-1**:

![[fig-6-01.png]]
*Figure 6-1: Kết hợp replication và partitioning: mỗi node vừa là leader cho một số partition, vừa là follower cho các partition khác.*

**Giải thích từng bước theo Figure 6-1:**
1. Cụm gồm 4 máy (`Node 1`, `Node 2`, `Node 3`, `Node 4`) chia sẻ 4 partitions (`Partition 1` đến `Partition 4`).
2. Mỗi partition có **1 Leader** và **2 Followers** nằm rải rác trên các node khác nhau:
   - `Node 1` giữ `Partition 1 Leader`, `Partition 2 Follower`, `Partition 3 Follower`.
   - `Node 2` giữ `Partition 2 Follower`, `Partition 3 Leader`, `Partition 4 Follower`.
   - `Node 3` giữ `Partition 1 Follower`, `Partition 2 Leader`, `Partition 4 Follower`.
   - `Node 4` giữ `Partition 1 Follower`, `Partition 3 Follower`, `Partition 4 Leader`.
3. Các mũi tên xám biểu diễn **replication streams (per partition)**: chẳng hạn khi có người dùng thực hiện **Writing to partition 4**, lệnh ghi đi thẳng vào `Partition 4 Leader` trên `Node 4`, sau đó `Node 4` phát luồng sao chép sang hai `Partition 4 Follower` ở `Node 2` và `Node 3`. Cách bố trí xen kẽ này giúp không một node nào phải gánh vai trò Leader cho tất cả partitions.

---

## 2. Mục tiêu: Tránh Skew và Hot Spots

Giả sử cụm có **10 nodes** (tạm bỏ qua replication). Nếu dữ liệu và truy vấn được phân bổ công bằng, về mặt lý thuyết cụm có thể xử lý **gấp 10 lần dung lượng dữ liệu** và **gấp 10 lần thông lượng đọc/ghi** của một node đơn lẻ.

Ngược lại, nếu việc chia mảnh mất cân bằng khiến một số partition gánh nhiều dữ liệu hoặc truy vấn hơn phần còn lại, ta gọi hiện tượng đó là **skew** (độ lệch). Trong trường hợp cực đoan, toàn bộ tải dồn hết vào một partition duy nhất, khiến **9 trên 10 node ngồi chơi** và toàn hệ thống bị nghẽn cổ chai ở một node duy nhất — partition gánh tải quá cao này gọi là **hot spot**.

*Tại sao không gán bản ghi vào node một cách ngẫu nhiên (random)?* Gán ngẫu nhiên giúp dữ liệu dàn cực đều, nhưng gây ra thảm họa khi đọc: bạn không biết bản ghi cần tìm nằm ở node nào, nên bắt buộc phải **truy vấn song song tất cả các node** cho mỗi lần đọc. Do đó, với mô hình key-value (truy cập bản ghi qua primary key), ta cần các chiến lược định vị chính xác partition.

---

## 3. Partitioning by Key Range (Phân mảnh theo dải khóa)

Chiến lược đầu tiên là gán một **dải khóa liên tục** (từ giá trị nhỏ nhất đến lớn nhất) cho mỗi partition — giống hệt cách sắp xếp các tập của một bộ bách khoa toàn thư giấy như minh họa ở **Figure 6-2**:

![[fig-6-02.png]]
*Figure 6-2: Một bộ bách khoa toàn thư giấy được phân mảnh theo dải khóa (key range).*

**Giải thích theo Figure 6-2:**
- Bộ sách gồm **12 tập** (tương ứng 12 partitions đánh số `1` đến `12`) được xếp liên tiếp theo thứ tự bảng chữ cái: tập 1 chứa `A-ak — Bayes`, tập 2 chứa `Bayeu — Ceanothus`, ..., tập 7 chứa `Krasnokamsk — Menadra`, ..., tập 12 chứa `Trudeau — Zywiec`.
- **Ranh giới các dải không nhất thiết cách đều nhau:** Tập 1 chỉ bao phủ chữ `A` và `B`, trong khi tập 12 phải gộp cả `T, U, V, X, Y, Z`. Nếu chia máy móc mỗi tập 2 chữ cái, sẽ có tập cực dày và tập cực mỏng. Vì vậy, **ranh giới partition phải tự thích nghi với phân phối dữ liệu thực tế** (do quản trị viên cấu hình thủ công hoặc database tự động chia tách như [[03 - Rebalancing Partitions]]).
- Các hệ thống sử dụng chiến lược này: **Bigtable**, **HBase**, **RethinkDB**, và **MongoDB trước phiên bản 2.4**.

### Ưu điểm: Range Scans cực nhanh
Bên trong mỗi partition, khóa được lưu theo **thứ tự sắp xếp** (ví dụ dùng [[02 - SSTables and LSM-Trees]]). Nhờ vậy, các truy vấn **range scan** rất hiệu quả, và bạn có thể coi khóa chính như một **concatenated index** (chỉ mục ghép nhiều cột) để lấy nhiều bản ghi liên quan trong một lần truy vấn. Ví dụ: với hệ thống cảm biến có khóa là timestamp (`year-month-day-hour-minute-second`), bạn có thể quét toàn bộ dữ liệu đo đạc trong một tháng chỉ bằng một range scan gọn nhẹ.

> [!warning] Hot Spot với khóa tăng dần (Monotonically Increasing Keys)
> Nhược điểm chí mạng của Key Range Partitioning là các mẫu truy cập tuần tự sẽ tạo **hot spot**. Nếu khóa là `timestamp` và mỗi partition phụ trách một ngày, thì mọi dữ liệu cảm biến gửi về theo thời gian thực đều mang timestamp "hôm nay" và **đổ dồn vào duy nhất một partition** (partition của ngày hiện tại), trong khi tất cả các partition khác ngồi nhàn rỗi.
> - **Cách khắc phục:** Đổi phần đầu của khóa bằng một thuộc tính khác có tính phân tán cao, ví dụ ghép `sensor_name` lên trước: `(sensor_name, timestamp)`. Khi nhiều cảm biến cùng ghi đồng thời, tải ghi sẽ dàn đều sang nhiều partition. Đánh đổi là khi muốn đọc dữ liệu của nhiều cảm biến trong một khoảng thời gian, ứng dụng phải chạy **nhiều range query riêng lẻ** cho từng `sensor_name`.

---

## 4. Partitioning by Hash of Key (Phân mảnh theo hàm băm khóa)

Để triệt tiêu nguy cơ lệch tải và hot spot từ các khóa tuần tự, nhiều hệ thống phân tán sử dụng **hash function** (hàm băm) để quyết định partition của một khóa. Một hàm băm tốt biến dữ liệu đầu vào (dù giống nhau sát nút) thành các con số phân bố đều đặn trong dải giá trị (ví dụ số nguyên 32-bit từ $0$ đến $2^{32} - 1$).

- **Lựa chọn hàm băm:** Không cần hàm băm bảo mật mật mã học (*cryptographically strong*). **Cassandra** và **MongoDB** dùng **MD5**, **Voldemort** dùng **Fowler–Noll–Vo (FNV)**.
- **Cảnh báo hàm băm tích hợp của ngôn ngữ:** Không được dùng `Object.hashCode()` trong Java hay `Object#hash` trong Ruby cho hệ thống phân tán, vì cùng một khóa nhưng chạy trên các tiến trình (process) khác nhau có thể sinh ra **giá trị hash khác nhau**.

Sau khi băm khóa, thay vì gán dải khóa gốc, ta gán cho mỗi partition một **dải giá trị băm** (*hash range*). **Figure 6-3** minh họa cơ chế này với 8 partitions (`p0` đến `p7`):

![[fig-6-03.png]]
*Figure 6-3: Phân mảnh dữ liệu theo giá trị băm (hash) của khóa.*

**Giải thích từng bước theo Figure 6-3:**
1. Dải giá trị từ `0` đến `65,535` (tương ứng **2 byte đầu tiên của MD5 hash**, $2^{16} - 1$) được chia đều thành 8 partitions: `p0` (`0`–`8,191`), `p1`, `p2` (kết thúc ở `24,575`? trên trục ghi mốc `16,383` tại ranh giới `p1`/`p2`, `32,767` tại ranh giới `p3`/`p4`, `49,151` tại ranh giới `p5`/`p6`, và `65,535` tại cuối `p7`).
2. Các chuỗi timestamp nối tiếp nhau cực kỳ giống nhau nhưng cho ra các giá trị hash nhảy cóc hoàn toàn ngẫu nhiên:
   - `"2014-04-19 17:08:10"` $\rightarrow$ `7,372` $\rightarrow$ rơi vào **`p0`**.
   - `"2014-04-19 17:08:11"` $\rightarrow$ `18,805` $\rightarrow$ rơi vào **`p2`**.
   - `"2014-04-19 17:08:12"` $\rightarrow$ `50,537` $\rightarrow$ rơi vào **`p6`**.
   - `"2014-04-19 17:08:13"` $\rightarrow$ `31,579` $\rightarrow$ rơi vào **`p3`**.
   - `"2014-04-19 17:08:14"` $\rightarrow$ `62,253` $\rightarrow$ rơi vào **`p7`**.
   - `"2014-04-19 17:08:15"` $\rightarrow$ `24,510` $\rightarrow$ rơi vào **`p2`** (sát ranh giới `p3`).

> [!note] Hiểu đúng về thuật ngữ "Consistent Hashing"
> **Consistent Hashing** (do Karger et al. định nghĩa năm 1997) ban đầu được thiết kế cho hệ thống cache phân tán trên Internet (như **CDN**), sử dụng các ranh giới partition chọn ngẫu nhiên (*pseudorandom*) để tránh cần điều phối trung tâm. Từ "consistent" ở đây **không liên quan gì đến replica consistency (Ch05) hay ACID consistency (Ch07)**. Trong thực tế cơ sở dữ liệu, cách chọn ranh giới ngẫu nhiên này hoạt động không tốt bằng các chiến lược ở [[03 - Rebalancing Partitions]], nên DDIA khuyên tránh lạm dụng thuật ngữ *consistent hashing* và gọi thẳng là **hash partitioning**.

### Đánh đổi của Hash Partitioning & Giải pháp lai của Cassandra
Bằng việc băm khóa, **ta đánh mất hoàn toàn khả năng range query hiệu quả**: các khóa vốn liền kề nhau giờ bị văng rải rác sang mọi partition.
- Trong **MongoDB** (khi bật *hash-based sharding*), mọi truy vấn range query bắt buộc phải gửi tới **tất cả các partition**.
- **Riak**, **Couchbase**, và **Voldemort** không hỗ trợ range query trên primary key.

**Giải pháp dung hòa của Cassandra:** Cassandra cho phép khai báo **compound primary key** gồm nhiều cột, ví dụ `(user_id, update_timestamp)`:
- **Chỉ cột đầu tiên** (`user_id`) được đem đi **hash** để xác định partition.
- **Các cột còn lại** (`update_timestamp`) được dùng làm **concatenated index** để sắp xếp dữ liệu ngay bên trong **SSTables** của partition đó.
- Kết quả: Bạn không thể chạy range query trên `user_id`, nhưng nếu chỉ định cố định một `user_id`, bạn có thể **range scan cực nhanh** toàn bộ bài đăng của người dùng đó theo khoảng thời gian, rất lý tưởng cho mô hình dữ liệu *one-to-many* trên mạng xã hội.

---

## 5. Skewed Workloads & Giải tỏa Hot Spots (Bài toán Người nổi tiếng)

Hàm băm giúp dàn đều các khóa khác nhau, nhưng **nếu toàn bộ lưu lượng đọc/ghi cùng nhắm vào một khóa duy nhất** thì hash partitioning hoàn toàn bất lực — vì `hash(key)` của cùng một ID luôn trả về cùng một partition.

Ví dụ kinh điển: trên mạng xã hội, một **người nổi tiếng (celebrity)** có hàng triệu người theo dõi đăng một bài viết mới, gây ra cơn bão bình luận/tương tác đổ dồn vào cùng một `user_id` hoặc `post_id` (như sự cố 3% server của Twitter từng phải phục vụ riêng cho Justin Bieber).

Hiện nay, hầu hết hệ thống lưu trữ dữ liệu **chưa tự động bù trừ** cho kiểu lệch tải cực đoan này, nên **tầng ứng dụng** phải tự xử lý:
1. **Kỹ thuật thêm hậu tố/tiền tố ngẫu nhiên (Key Salting):** Nếu biết trước một khóa rất "nóng", ứng dụng gắn thêm một số ngẫu nhiên (chỉ cần 2 chữ số thập phân từ `00` đến `99`) vào đầu hoặc cuối khóa. Thao tác này **chia nhỏ tải ghi thành 100 khóa khác nhau**, cho phép phân tán ra nhiều partition khác nhau.
2. **Đánh đổi (Trade-offs):**
   - **Chi phí đọc tăng gấp 100 lần:** Khi cần đọc dữ liệu của khóa nóng đó, ứng dụng phải đọc từ **cả 100 khóa con** rồi tự gộp kết quả lại.
   - **Chi phí quản lý (Bookkeeping):** Chỉ nên áp dụng kỹ thuật tách khóa cho số ít khóa cực nóng; nếu áp dụng đại trà cho hàng triệu khóa bình thường sẽ gây lãng phí khổng lồ. Do đó, ứng dụng phải tự theo dõi danh sách các khóa nào đang được tách.

---

## 6. Liên kết mở rộng
- Tiếp theo: [[02 - Partitioning and Secondary Indexes]] — Bài toán hóc búa khi truy vấn không qua primary key.
- Liên quan: [[03 - Rebalancing Partitions]], [[Ch06 - Partitioning]].
