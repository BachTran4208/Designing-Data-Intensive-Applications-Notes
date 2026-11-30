---
tags:
  - ddia
  - partitioning
  - secondary-index
  - local-index
  - global-index
  - scatter-gather
part: "Part II - Distributed Data"
chapter: "Ch06"
status: complete
aliases:
  - Partitioning and Secondary Indexes
  - Document-Partitioned Indexes
  - Term-Partitioned Indexes
  - Local vs Global Secondary Index
related:
  - "[[Ch06 - Partitioning]]"
  - "[[01 - Partitioning of Key-Value Data (Key Range vs. Hash)]]"
  - "[[03 - Rebalancing Partitions]]"
  - "[[Ch07 - Transactions]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 02 - Partitioning and Secondary Indexes

> [!important] Core Principle (Nguyên lý cốt lõi)
> Khác với primary key (định danh duy nhất giúp định tuyến thẳng tới 1 partition), **secondary index** không ánh xạ gọn gàng vào các partition vì các bản ghi có cùng giá trị thuộc tính (ví dụ: tất cả xe màu đỏ) thường nằm rải rác ở nhiều partition khác nhau. Có hai kiến trúc đánh chỉ mục thứ cấp: **Document-Partitioned (Local Index)** giúp ghi nhanh trên 1 partition nhưng đọc phải *scatter/gather* qua toàn bộ cụm; ngược lại, **Term-Partitioned (Global Index)** giúp đọc nhanh trên 1 partition nhưng ghi chậm, phức tạp và thường phải cập nhật bất đồng bộ (*asynchronous*).

---

## 1. Bối cảnh & Bài toán

Nếu dữ liệu chỉ truy cập qua *primary key*, ta dễ dàng tính ra partition chứa nó. Nhưng thực tế, người dùng luôn cần tìm kiếm theo thuộc tính phụ (**secondary index**): *"tìm mọi hành động của user 123"*, *"tìm mọi bài viết chứa từ hogwash"*, hay *"tìm mọi chiếc xe màu đỏ"*.

- Secondary index là xương sống của RDBMS, phổ biến trong document databases, là lý do tồn tại của các search server như **Solr** và **Elasticsearch**, và một số key-value stores như **Riak** cũng bổ sung tính năng này (trong khi **HBase** hay **Voldemort** né tránh vì độ phức tạp cài đặt).
- **Cảnh báo nếu tự cài đặt ở tầng ứng dụng:** Nếu database chỉ hỗ trợ key-value mà bạn tự viết mapping từ giá trị sang document ID trong code ứng dụng, các lỗi **race conditions** và lỗi ghi gián đoạn (*intermittent write failures*) rất dễ làm index bị lệch pha (*out of sync*) với dữ liệu gốc nếu không có giao dịch đa đối tượng ([[Ch07 - Transactions]]).

Để database tự quản lý secondary index trên dữ liệu đã phân mảnh, có hai hướng tiếp cận chính.

---

## 2. Partitioning Secondary Indexes by Document (Local Index)

Hãy xét bài toán trang web bán ô tô cũ: mỗi tin đăng có một `document ID` duy nhất và được phân mảnh theo `document ID` (ví dụ ID `0`–`499` vào `Partition 0`, ID `500`–`999` vào `Partition 1`). Người dùng cần lọc xe theo màu sắc (`color`) và hãng xe (`make`). Cơ chế **Document-Partitioned Index** hoạt động như **Figure 6-4**:

![[fig-6-04.png]]
*Figure 6-4: Phân mảnh secondary index theo document (Local Index).*

**Giải thích từng bước theo Figure 6-4:**
1. Mỗi partition hoàn toàn độc lập và tự duy trì một bảng **SECONDARY INDEXES (Partitioned by document)** chỉ chứa các document nằm trong chính partition đó:
   - Trên **`Partition 0`**, **PRIMARY KEY INDEX** chứa `191` (`color: "red"`, `make: "Honda"`, `location: "Palo Alto"`), `214` (`black`, `Dodge`), `306` (`red`, `Ford`). Do đó, bảng secondary index cục bộ của nó lưu `color:red -> [191, 306]`, `color:black -> [214]`, `color:yellow -> []`, `make:Honda -> [191]`, v.v.
   - Trên **`Partition 1`**, **PRIMARY KEY INDEX** chứa `515` (`silver`, `Ford`), `768` (`red`, `Volvo`, `Cupertino`), `893` (`silver`, `Audi`). Bảng secondary index cục bộ của nó lưu `color:red -> [768]`, `color:silver -> [515, 893]`, `color:black -> []`, v.v.
2. **Khi ghi (Write):** Để thêm, sửa hoặc xóa một document, bạn **chỉ cần làm việc với duy nhất 1 partition** chứa `document ID` đó. Vì tính cục bộ này, nó được gọi là **local index**.
3. **Khi đọc (Read):** Khi người dùng hỏi *"I am looking for a red car"*, xe màu đỏ nằm ở cả `Partition 0` (`191`, `306`) lẫn `Partition 1` (`768`). Hệ thống bắt buộc phải gửi truy vấn tới **tất cả các partition** và gom kết quả lại — kỹ thuật này gọi là **scatter/gather**.

> [!warning] Tail Latency Amplification trong Scatter/Gather
> Dù các truy vấn tới từng partition được gửi song song, mô hình **scatter/gather** khiến thao tác đọc trên secondary index trở nên đắt đỏ và cực kỳ nhạy cảm với **tail latency amplification** (hiện tượng độ trễ tổng bị kéo chậm bởi node phản hồi chậm nhất trong cụm — xem [[Ch01 - Reliable, Scalable, Maintainable]]).
> Dù vậy, vì ưu điểm ghi đơn giản và cô lập, rất nhiều hệ thống lớn sử dụng local index: **MongoDB**, **Riak**, **Cassandra**, **Elasticsearch**, **SolrCloud**, và **VoltDB**. Các nhà cung cấp thường khuyến nghị thiết kế khóa phân mảnh sao cho truy vấn chỉ chạm 1 partition nếu có thể, nhưng điều này bất khả thi khi lọc đồng thời nhiều secondary index (ví dụ vừa lọc `color` vừa lọc `make`).

---

## 3. Partitioning Secondary Indexes by Term (Global Index)

Thay vì mỗi partition giữ một mảnh index riêng, ta xây dựng một **global index** bao quát toàn bộ dữ liệu. Tuy nhiên, nếu dồn toàn bộ global index lên một node duy nhất thì node đó sẽ thành điểm nghẽn cổ chai; vì vậy bản thân **global index cũng phải được phân mảnh**, nhưng theo một quy tắc khác với primary key — gọi là **Term-Partitioned Index** (phân mảnh theo từ khóa/giá trị), minh họa trong **Figure 6-5**:

![[fig-6-05.png]]
*Figure 6-5: Phân mảnh secondary index theo term (Global Index).*

**Giải thích từng bước theo Figure 6-5:**
1. Các bản ghi gốc trong **PRIMARY KEY INDEX** vẫn nằm ở `Partition 0` (`191`, `214`, `306`) và `Partition 1` (`515`, `768`, `893`).
2. Tuy nhiên, bảng **SECONDARY INDEXES (Partitioned by term)** được chia theo bảng chữ cái của *term* (ví dụ tên màu từ `a`–`r` vào `Partition 0`, từ `s`–`z` vào `Partition 1`; hãng xe từ `a`–`f` vào `Partition 0`, từ `h`–`z` vào `Partition 1`):
   - Trên **`Partition 0`**, mục `color:red -> [191, 306, 768]` gom ID của **mọi chiếc xe màu đỏ trên toàn cụm** (bao gồm cả ID `768` vốn nằm ở `Partition 1`). Tương tự `make:Ford -> [306, 515]`, `make:Audi -> [893]`.
   - Trên **`Partition 1`**, lưu các mục `color:silver -> [515, 893]`, `make:Honda -> [191]`, `make:Volvo -> [768]`.
3. **Khi đọc (Read):** Khi người dùng hỏi *"I am looking for a red car"*, hệ thống **chỉ cần gửi 1 yêu cầu duy nhất** tới `Partition 0` (nơi quản lý term `color:red`) và nhận ngay đủ danh sách `[191, 306, 768]` mà không cần *scatter/gather*.
4. **Khi ghi (Write):** Quan sát các mũi tên nét đứt từ bản ghi `893` (`color: "silver"`, `make: "Audi"`, `location: "Santa Clara"`) trên `Partition 1`: chỉ một lệnh ghi/sửa chiếc xe `893` phải tỏa ra cập nhật **nhiều partition index khác nhau** (`make:Audi` trên `Partition 0`, `color:silver` trên `Partition 1`, và `location:Santa Clara` ở một partition khác nữa).

*(Lưu ý: Tương tự primary key, global index cũng có thể phân mảnh theo **term trực tiếp** để hỗ trợ range scan trên các trường số như giá xe, hoặc theo **hash của term** để dàn đều tải).*

### Đánh đổi của Global Index: Ghi chậm & Cập nhật bất đồng bộ
- **Lý tưởng:** Mỗi khi ghi một document, tất cả các partition chứa term của document đó phải được cập nhật ngay lập tức. Nhưng điều này đòi hỏi **distributed transaction** xuyên nhiều partition — thứ rất đắt đỏ và không phải database nào cũng hỗ trợ (xem [[Ch07 - Transactions]] và [[Ch09 - Consistency and Consensus]]).
- **Thực tế:** Các global secondary index thường được **cập nhật bất đồng bộ (asynchronous)**. Nghĩa là ngay sau khi ghi xong, nếu đọc lại từ index bạn có thể chưa thấy thay đổi mới nhất:
  - **Amazon DynamoDB** cam kết Global Secondary Indexes (GSI) thường đồng bộ trong vòng một phần nhỏ của giây ở điều kiện bình thường, nhưng có thể trễ lâu hơn khi hạ tầng gặp sự cố.
  - Các hệ thống khác dùng global term-partitioned index gồm: tính năng **Riak Search** và **Oracle Data Warehouse** (cho phép chọn giữa local và global index).

---

## 4. Bảng so sánh Local Index vs. Global Index

| Tiêu chí | Document-Partitioned (Local Index) | Term-Partitioned (Global Index) |
| :--- | :--- | :--- |
| **Cách lưu index** | Nằm cùng partition với document gốc | Phân mảnh riêng biệt theo giá trị *term* |
| **Thao tác Ghi (Write)** | **Nhanh, đơn giản** — chỉ chạm 1 partition | **Chậm, phức tạp** — chạm nhiều partition |
| **Thao tác Đọc (Read)** | **Đắt** — phải *scatter/gather* toàn cụm, dễ dính *tail latency* | **Nhanh** — chỉ cần hỏi đúng 1 partition |
| **Tính nhất quán Index** | Dễ đồng bộ tức thì với dữ liệu gốc | Thường cập nhật **bất đồng bộ** (trừ khi dùng distributed transaction) |
| **Hệ thống tiêu biểu** | MongoDB, Riak, Cassandra, Elasticsearch, SolrCloud, VoltDB | DynamoDB (GSI), Riak Search, Oracle Data Warehouse |

---

## 5. Liên kết mở rộng
- Trước đó: [[01 - Partitioning of Key-Value Data (Key Range vs. Hash)]]
- Tiếp theo: [[03 - Rebalancing Partitions]] — Chuyện gì xảy ra với các partition khi thêm hoặc bớt máy?
