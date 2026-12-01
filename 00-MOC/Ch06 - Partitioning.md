---
tags:
  - ddia
  - moc
  - partitioning
  - sharding
  - distributed-data
part: "Part II - Distributed Data"
chapter: "Ch06"
status: complete
aliases:
  - Chapter 6
  - Partitioning
  - Sharding
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch05 - Replication]]"
  - "[[Ch07 - Transactions]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[Ch09 - Consistency and Consensus]]"
  - "[[Ch10 - Batch Processing]]"
---

# Chapter 6: Partitioning

> [!important] Bức tranh toàn cảnh (The Big Picture)
> Nếu [[Ch05 - Replication]] giải quyết bài toán giữ nhiều bản sao giống nhau của cùng một dữ liệu trên nhiều máy, thì **Partitioning** (còn gọi là *sharding*, *region*, *tablet*, *vnode*, *vBucket*) giải quyết nửa còn lại của dữ liệu phân tán: **chia nhỏ một tập dữ liệu quá lớn hoặc tải truy vấn quá cao thành nhiều phân mảnh độc lập trên cụm shared-nothing**. Trong thực tế, partitioning luôn kết hợp với replication (Figure 6-1) để vừa mở rộng quy mô (*scalability*), vừa chịu lỗi (*fault tolerance*).

---

## Danh sách 4 Note chuyên sâu của Chương 6

1. [[01 - Partitioning of Key-Value Data (Key Range vs. Hash)]]
   *Kết hợp Partitioning + Replication (Figure 6-1), khái niệm Skew & Hot spot, **Key Range Partitioning** (Figure 6-2 — hỗ trợ range scan nhưng dễ nghẽn hot spot theo timestamp), **Hash Partitioning** (Figure 6-3 — MD5/FNV, cảnh báo `hashCode()`, hiểu đúng *Consistent Hashing*, giải pháp lai compound key của Cassandra), và kỹ thuật tách khóa nóng (salting) cho bài toán Celebrity.*
2. [[02 - Partitioning and Secondary Indexes]]
   *Hai kiến trúc đánh chỉ mục thứ cấp: **Document-Partitioned / Local Index** (Figure 6-4 — ghi 1 partition, đọc *scatter/gather* dễ dính *tail latency amplification*) và **Term-Partitioned / Global Index** (Figure 6-5 — đọc 1 partition, ghi phức tạp nhiều partition và thường cập nhật bất đồng bộ như DynamoDB GSI).*
3. [[03 - Rebalancing Partitions]]
   *3 yêu cầu tối thiểu của rebalancing, tại sao không dùng `hash mod N`, và 3 chiến lược thực tế: **Fixed number of partitions** (Figure 6-6 — Riak, Elasticsearch, Couchbase), **Dynamic partitioning** (HBase 10 GB split/merge, MongoDB >= 2.4, pre-splitting), **Proportionally to nodes** (Cassandra 256 vnodes/node); cùng tranh luận **Automatic vs. Manual rebalancing** (nguy cơ cascading failure).*
4. [[04 - Request Routing and Parallel Query Execution]]
   *Bài toán Service Discovery, 3 mô hình định tuyến (Figure 6-7 — forwarding, routing tier, partition-aware client), **ZooKeeper** (Figure 6-8 — Espresso/Helix, HBase, SolrCloud, Kafka) vs. **Gossip** (Cassandra, Riak) vs. `mongos` / `moxi`, và thực thi truy vấn song song trong **MPP databases**.*

---

## Tổng kết Chương 6 (Chapter Summary — Theo mạch sách DDIA)

Trong chương này, chúng ta đã khám phá các phương pháp khác nhau để chia nhỏ một tập dữ liệu khổng lồ thành các tập con nhỏ hơn (**partitioning**). Partitioning trở nên bắt buộc khi khối lượng dữ liệu và nhu cầu xử lý vượt quá giới hạn của một máy đơn lẻ.

Mục tiêu cốt lõi của partitioning là **dàn đều dữ liệu và tải truy vấn (read/write) qua nhiều máy**, tránh hiện tượng **hot spots** (những node phải gánh tải cao bất thường). Điều này đòi hỏi phải chọn đúng chiến lược phân mảnh phù hợp với đặc thù dữ liệu, đồng thời phải **rebalance** các partition khi thêm hoặc bớt node khỏi cụm.

### 1. Hai chiến lược phân mảnh khóa chính (và giải pháp lai)
- **Key range partitioning ([[01 - Partitioning of Key-Value Data (Key Range vs. Hash)]]):** Các khóa được sắp xếp theo thứ tự và mỗi partition quản lý một dải khóa liên tục từ giá trị nhỏ nhất đến lớn nhất.
  - *Ưu điểm:* Hỗ trợ **range queries** cực kỳ hiệu quả.
  - *Nhược điểm:* Nguy cơ tạo **hot spots** nếu ứng dụng thường xuyên truy cập các khóa nằm sát nhau theo thứ tự sắp xếp (ví dụ timestamp tăng dần).
  - *Rebalancing:* Thường chia tách động (**dynamic partitioning**) bằng cách tách đôi dải khóa thành 2 dải con khi một partition phình quá lớn.
- **Hash partitioning ([[01 - Partitioning of Key-Value Data (Key Range vs. Hash)]]):** Áp dụng một hàm băm lên khóa và giao cho mỗi partition một dải giá trị băm.
  - *Ưu điểm:* Dàn đều tải tốt hơn nhiều.
  - *Nhược điểm:* Phá hủy hoàn toàn thứ tự sắp xếp của khóa, khiến range queries trở nên kém hiệu quả.
  - *Rebalancing:* Thường tạo sẵn một **số lượng partition cố định** từ đầu, gán nhiều partition cho mỗi node, và di chuyển nguyên vẹn từng partition khi thêm/bớt node (hoặc dùng dynamic partitioning / tỷ lệ thuận với số node).
- **Giải pháp lai (Hybrid approaches):** Ví dụ dùng **compound key** như trong Cassandra: dùng phần đầu của khóa (đem đi băm) để xác định partition, và phần còn lại làm thứ tự sắp xếp bên trong partition.

### 2. Tương tác giữa Partitioning và Secondary Indexes
Bản thân secondary index cũng bắt buộc phải được phân mảnh ([[02 - Partitioning and Secondary Indexes]]), với hai phương pháp chính:
- **Document-partitioned indexes (Local indexes):** Secondary index được lưu ngay trong cùng partition với primary key và dữ liệu gốc. Khi ghi chỉ cần cập nhật **1 partition**, nhưng khi đọc theo secondary index phải thực hiện **scatter/gather** qua tất cả các partition.
- **Term-partitioned indexes (Global indexes):** Secondary index được phân mảnh riêng biệt theo chính giá trị được đánh chỉ mục (*term*). Một mục trong index có thể trỏ tới các bản ghi nằm ở mọi partition khác nhau. Khi ghi một document có thể phải cập nhật **nhiều partition** của index (thường làm bất đồng bộ), nhưng khi đọc chỉ cần truy vấn **1 partition duy nhất**.

### 3. Định tuyến yêu cầu & Giới hạn độc lập của Partition
Cuối cùng, chúng ta đã xem xét các kỹ thuật định tuyến truy vấn tới đúng partition ([[04 - Request Routing and Parallel Query Execution]]), từ cân bằng tải nhận biết phân mảnh (*partition-aware load balancing* với ZooKeeper hoặc Gossip) cho tới các bộ máy thực thi truy vấn song song (**MPP**) trong kho dữ liệu phân tích.

Về mặt thiết kế, mỗi partition hoạt động gần như độc lập hoàn toàn — chính sự độc lập đó giúp database phân mảnh mở rộng quy mô ra nhiều máy. Tuy nhiên, **những thao tác cần ghi đồng thời vào nhiều partition** lại rất khó suy luận và xử lý: ví dụ, chuyện gì xảy ra nếu lệnh ghi vào partition này thành công nhưng partition kia lại thất bại?

> [!tip] Lời khuyên thực tiễn (Practical Takeaway)
> Hãy chọn **partition key** sao cho phần lớn truy vấn nghiệp vụ chỉ chạm tới **một partition duy nhất**, tránh lạm dụng *scatter/gather* trên secondary index và luôn dự phòng cơ chế tách khóa (*salting*) cho các *hot key* cực đoan. Khi vận hành, ưu tiên **human-in-the-loop rebalancing** để tránh kích hoạt *cascading failure* lúc cụm đang quá tải.

*(Trong [[Ch07 - Transactions]], chúng ta sẽ giải quyết bài toán đảm bảo tính toàn vẹn và cô lập khi một thao tác phải đọc và ghi đồng thời trên nhiều bản ghi hoặc nhiều partition).*
