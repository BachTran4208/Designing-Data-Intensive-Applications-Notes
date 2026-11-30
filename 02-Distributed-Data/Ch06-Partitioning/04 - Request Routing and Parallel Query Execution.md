---
tags:
  - ddia
  - partitioning
  - request-routing
  - service-discovery
  - zookeeper
  - gossip
  - mpp
part: "Part II - Distributed Data"
chapter: "Ch06"
status: complete
aliases:
  - Request Routing
  - Service Discovery in Partitioned Databases
  - Parallel Query Execution
  - MPP Databases
related:
  - "[[Ch06 - Partitioning]]"
  - "[[03 - Rebalancing Partitions]]"
  - "[[Ch09 - Consistency and Consensus]]"
  - "[[Ch10 - Batch Processing]]"
---

# 04 - Request Routing and Parallel Query Execution

> [!important] Core Principle (Nguyên lý cốt lõi)
> Khi dữ liệu đã phân mảnh và liên tục thay đổi vị trí do *rebalancing*, hệ thống đối mặt với bài toán **Service Discovery**: làm thế nào để một yêu cầu đọc/ghi tìm đến đúng địa chỉ IP và port của node đang giữ partition tương ứng? Có 3 mô hình định tuyến (node tự chuyển tiếp, routing tier trung gian, hoặc client tự nhận biết) và 2 cơ chế đồng bộ metadata (dịch vụ điều phối tập trung như **ZooKeeper** hoặc giao thức **Gossip** phi tập trung). Ngoài ra, các hệ thống phân tích **MPP** còn chia nhỏ các truy vấn SQL phức tạp để thực thi song song trên nhiều partition.

---

## 1. Bối cảnh: Bài toán Service Discovery trong Database phân mảnh

Sau khi chia nhỏ dữ liệu và thực hiện rebalancing ([[03 - Rebalancing Partitions]]), bảng ánh xạ từ *partition* sang *node* không đứng yên mà thay đổi theo thời gian. Khi client muốn đọc hoặc ghi khóa `"foo"`, thành phần nào sẽ trả lời câu hỏi: *"Khóa này thuộc partition nào, và partition đó đang nằm ở IP và port nào?"*

Đây là một trường hợp cụ thể của bài toán **Service Discovery** trong hệ thống phân tán.

---

## 2. Ba mô hình Request Routing (Định tuyến yêu cầu)

Ở mức kiến trúc tổng quát, có **3 cách tiếp cận** để định tuyến yêu cầu tới đúng node, được minh họa trong **Figure 6-7**:

![[fig-6-07.png]]
*Figure 6-7: Ba cách khác nhau để định tuyến một yêu cầu tới đúng node.*

**Giải thích từng mô hình theo Figure 6-7** *(với dải gạch chéo biểu thị "tri thức về việc partition nào được gán cho node nào")*:
1. **Cách 1 — Client kết nối tới bất kỳ node nào (Node-level forwarding):**
   - `client` chọn ngẫu nhiên `node 0` (ví dụ qua round-robin load balancer) để gửi lệnh `get "foo"`.
   - Tất cả các node (`node 0`, `node 1`, `node 2`) đều giữ bảng ánh xạ partition-to-node. Nếu `node 0` tình cờ giữ `"foo"`, nó xử lý luôn; nếu không, nó thấy `"foo" lives on node 2` nên **chuyển tiếp (forward)** yêu cầu sang `node 2`, nhận kết quả rồi trả về cho client.
2. **Cách 2 — Qua tầng định tuyến trung gian (Routing Tier):**
   - `client` gửi mọi yêu cầu (`get "foo"`) tới một **routing tier** (đóng vai trò *partition-aware load balancer*).
   - Bản thân `routing tier` không xử lý dữ liệu mà chỉ giữ bảng ánh xạ, biết `"foo" lives on node 2` và chuyển thẳng yêu cầu tới `node 2`.
3. **Cách 3 — Client tự nhận biết phân mảnh (Partition-aware client):**
   - Chính `client` nắm giữ bảng ánh xạ partition-to-node, nên khi cần `get "foo"`, nó **kết nối trực tiếp tới `node 2`** mà không cần qua bất kỳ khâu trung gian nào.

---

## 3. Làm sao cập nhật tri thức ánh xạ khi Rebalancing?

Trong cả 3 cách trên, thách thức cốt lõi là: **làm sao thành phần ra quyết định định tuyến** (các node, routing tier, hoặc client) **biết được sự thay đổi vị trí partition một cách nhất quán?** Nếu các thành phần nhìn thấy bảng ánh xạ lệch nhau, yêu cầu sẽ bị gửi nhầm node. Việc đạt được đồng thuận phân tán rất khó (sẽ học kỹ ở [[Ch09 - Consistency and Consensus]]).

### Hướng A: Dùng Coordination Service tập trung (ZooKeeper)
Nhiều hệ thống dữ liệu phân tán giao việc lưu trữ metadata của cụm cho một dịch vụ điều phối độc lập như **Apache ZooKeeper**, minh họa trong **Figure 6-8**:

![[fig-6-08.png]]
*Figure 6-8: Sử dụng ZooKeeper để theo dõi sự phân công các partition tới các node.*

**Giải thích từng bước theo Figure 6-8:**
1. Các node lưu trữ (`node 0`, `node 1`, `node 2`) đăng ký trạng thái của mình với **ZooKeeper** (các mũi tên nét đứt hướng lên ZooKeeper).
2. **ZooKeeper** nắm giữ bản đồ ánh xạ chính thức (*authoritative mapping*), ví dụ như bảng bên phải hình:
   - `A-ak — Bayes` (`partition 0`) $\rightarrow$ `node 0` (`10.20.30.100`)
   - `Bayeu — Ceanothus` (`partition 1`) $\rightarrow$ `node 1` (`10.20.30.101`)
   - `Ceara — Deluc` (`partition 2`) $\rightarrow$ `node 2` (`10.20.30.102`)
   - ... lặp lại xen kẽ cho tới `Trudeau — Zywiec` (`partition 11`) $\rightarrow$ `node 2` (`10.20.30.102`).
3. **Routing tier** (hoặc *partition-aware client*) đăng ký theo dõi (*subscribe*) thông tin này từ ZooKeeper. Mỗi khi partition đổi chủ hoặc có node thêm/bớt, ZooKeeper chủ động thông báo cho `routing tier` cập nhật lại bảng định tuyến.
4. Khi `client` gửi `get "Danube"`, `routing tier` tra bảng thấy `"Danube"` nằm trong dải `Ceara — Deluc` (`partition 2`), tương ứng với **`node 2`** (`10.20.30.102`), nên chuyển thẳng yêu cầu tới `node 2`.

**Các hệ thống sử dụng kiến trúc này:**
- **LinkedIn Espresso:** Dùng **Helix** (xây trên ZooKeeper) làm cluster management + routing tier.
- **HBase**, **SolrCloud**, và **Apache Kafka:** Đều dùng **ZooKeeper** để theo dõi phân công partition.
- **MongoDB:** Kiến trúc tương tự nhưng tự xây dựng **config server** riêng và dùng các tiến trình **`mongos`** làm routing tier.

### Hướng B: Dùng Giao thức Gossip phi tập trung
**Cassandra** và **Riak** đi theo hướng khác: không phụ thuộc dịch vụ ngoài như ZooKeeper, các node trong cụm tự dùng **gossip protocol** để lan truyền thông tin thay đổi trạng thái cụm cho nhau. Client có thể gửi yêu cầu tới bất kỳ node nào, và node đó sẽ forward sang đúng node giữ partition (**Cách 1** trong Figure 6-7). Cách này đẩy thêm độ phức tạp vào các database node nhưng loại bỏ được điểm phụ thuộc vào dịch vụ điều phối bên ngoài.

*(Ghi chú thêm: **Couchbase** không tự động rebalance nên thiết kế đơn giản hơn, thường dùng routing tier tên là **`moxi`** để nhận cập nhật từ các node. Ngoài ra, khi client chỉ cần tìm IP của routing tier hoặc một node ngẫu nhiên, **DNS** là đủ vì danh sách IP ít thay đổi hơn hẳn bảng ánh xạ partition).*

---

## 4. Parallel Query Execution (Thực thi truy vấn song song)

Phần lớn chương này tập trung vào các truy vấn đọc/ghi đơn giản theo khóa (hoặc *scatter/gather* trên secondary index) — mức hỗ trợ điển hình của các **NoSQL** distributed datastores.

Tuy nhiên, các hệ thống **Massively Parallel Processing (MPP)** — tức các RDBMS phân tích chuyên dụng cho **Data Warehouse** — hỗ trợ các truy vấn phức tạp hơn nhiều gồm hàng loạt phép `JOIN`, lọc (`filtering`), nhóm (`grouping`), và tổng hợp (`aggregation`).
- **Bộ tối ưu truy vấn MPP (MPP query optimizer)** sẽ bẻ nhỏ một truy vấn phân tích khổng lồ thành nhiều giai đoạn thực thi (*execution stages*) và các phân mảnh dữ liệu nhỏ, sau đó chạy **song song (parallel)** đồng thời trên nhiều node của cụm.
- Các truy vấn quét qua phần lớn tập dữ liệu (*full dataset scans*) hưởng lợi cực lớn từ cơ chế thực thi song song này (sẽ phân tích sâu hơn ở [[Ch10 - Batch Processing]]).

---

## 5. Liên kết mở rộng
- Trước đó: [[03 - Rebalancing Partitions]]
- Tổng kết chương: [[Ch06 - Partitioning]]
- Chương tiếp theo: [[Ch07 - Transactions]] — Chuyện gì xảy ra khi một thao tác phải ghi đồng thời lên nhiều partition (một bên thành công, một bên thất bại)?
