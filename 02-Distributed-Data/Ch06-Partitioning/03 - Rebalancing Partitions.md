---
tags:
  - ddia
  - partitioning
  - rebalancing
  - dynamic-partitioning
  - vnodes
part: "Part II - Distributed Data"
chapter: "Ch06"
status: complete
aliases:
  - Rebalancing Partitions
  - Fixed Number of Partitions
  - Dynamic Partitioning
  - Automatic vs Manual Rebalancing
related:
  - "[[Ch06 - Partitioning]]"
  - "[[01 - Partitioning of Key-Value Data (Key Range vs. Hash)]]"
  - "[[04 - Request Routing and Parallel Query Execution]]"
  - "[[03 - B-Trees and Write-Ahead Log]]"
---

# 03 - Rebalancing Partitions

> [!important] Core Principle (Nguyên lý cốt lõi)
> Theo thời gian, cụm database luôn biến động (thêm node khi tăng tải/dung lượng, hoặc mất node do hỏng hóc). Quá trình dịch chuyển dữ liệu và tải truy vấn từ node này sang node khác gọi là **rebalancing**. Nguyên tắc vàng của rebalancing là **không dùng `hash(key) mod N`** (vì sẽ làm gần như toàn bộ dữ liệu phải di chuyển khi $N$ đổi), mà phải tách rời khái niệm *partition* khỏi *node* bằng các chiến lược: **Fixed Number of Partitions**, **Dynamic Partitioning**, hoặc **Partitioning Proportionally to Nodes**.

---

## 1. Bối cảnh & 3 Yêu cầu tối thiểu của Rebalancing

Trong quá trình vận hành, có 3 lý do chính buộc ta phải dịch chuyển tải giữa các node:
1. **Thông lượng truy vấn tăng:** Cần thêm CPU để gánh tải.
2. **Kích thước dữ liệu tăng:** Cần thêm ổ đĩa (disk) và RAM để lưu trữ.
3. **Một máy bị sập:** Các máy khác phải gánh thay trách nhiệm của máy bị hỏng.

Quá trình **rebalancing** dù áp dụng cho chiến lược phân mảnh nào cũng phải đáp ứng **3 yêu cầu tối thiểu**:
- **Công bằng (Fairness):** Sau khi rebalance, tải (dung lượng lưu trữ, số lượng read/write) phải được chia đều giữa các node.
- **Không gián đoạn (Zero downtime):** Trong suốt quá trình rebalance, database vẫn phải tiếp tục phục vụ các yêu cầu đọc và ghi bình thường.
- **Di chuyển tối thiểu (Minimal movement):** Không di chuyển nhiều dữ liệu hơn mức cần thiết, để quá trình rebalance diễn ra nhanh và giảm tối đa tải mạng lẫn disk I/O.

---

## 2. Cách KHÔNG NÊN làm: `hash(key) mod N`

Khi mới tiếp cận hash partitioning, nhiều người nghĩ ngay tới phép chia lấy dư `hash(key) mod N` (với $N$ là số node). Ví dụ với 10 node đánh số `0` đến `9`, khóa có `hash(key) = 123456` sẽ nằm ở `123456 mod 10 = 6` (Node 6).

> [!warning] Thảm họa di chuyển dữ liệu của `hash mod N`
> Khi số lượng node $N$ thay đổi, **hầu hết mọi khóa đều đổi kết quả phép chia lấy dư** và phải chuyển sang node khác:
> - Với $N = 10$: `123456 mod 10 = 6` $\rightarrow$ ở **Node 6**.
> - Thêm 1 node ($N = 11$): `123456 mod 11 = 3` $\rightarrow$ chuyển sang **Node 3**.
> - Thêm 1 node nữa ($N = 12$): `123456 mod 12 = 0` $\rightarrow$ chuyển sang **Node 0**.
> Việc di chuyển ồ ạt gần như toàn bộ dữ liệu mỗi lần tăng/giảm 1 node khiến `hash mod N` cực kỳ tốn kém và bất khả thi trong thực tế.

---

## 3. Ba chiến lược Rebalancing thực tế

### Chiến lược 1: Fixed Number of Partitions (Số lượng Partition cố định)
Giải pháp đơn giản và hiệu quả là **tạo sẵn số lượng partition nhiều hơn hẳn số node**, và gán nhiều partition cho mỗi node. Ví dụ: một cụm 10 nodes có thể được chia sẵn thành **1,000 partitions** ngay từ đầu, tức mỗi node giữ khoảng 100 partitions.

Khi một node mới gia nhập cụm, nó sẽ **lấy lại một vài partition nguyên vẹn từ mỗi node cũ** cho đến khi số partition cân bằng trở lại (khi xóa node thì làm ngược lại). Quá trình này được minh họa trong **Figure 6-6**:

![[fig-6-06.png]]
*Figure 6-6: Thêm một node mới vào cụm database có nhiều partition trên mỗi node.*

**Giải thích từng bước theo Figure 6-6:**
1. **Before rebalancing (4 nodes in cluster):** Cụm có tổng cộng **20 partitions** (`p0` đến `p19`) chia đều cho 4 node: `Node 0` (`p0, p4, p8, p12, p16`), `Node 1` (`p1, p5, p9, p13, p17`), `Node 2` (`p2, p6, p10, p14, p18`), `Node 3` (`p3, p7, p11, p15, p19`) — mỗi node giữ **5 partitions**.
2. **After rebalancing (5 nodes in cluster):** Khi `Node 4` gia nhập cụm, mỗi node cũ chỉ chuyển đúng **1 partition** sang `Node 4` (các mũi tên nét liền *partition migrated to another node*): `p4` từ `Node 0`, `p9` từ `Node 1`, `p14` từ `Node 2`, và `p19` từ `Node 3`.
3. Toàn bộ 16 partitions còn lại giữ nguyên vị trí trên các node cũ (các đường nét đứt *partition remains on the same node*). Kết quả: cả 5 node mỗi node giữ đúng **4 partitions**.
4. **Cơ chế bất biến:** Số lượng partition không đổi, ánh xạ từ `key` $\rightarrow$ `partition` không đổi; thứ duy nhất thay đổi là ánh xạ `partition` $\rightarrow$ `node`. Trong lúc dữ liệu đang truyền qua mạng (mất thời gian), các lệnh đọc/ghi vẫn dùng bảng phân công cũ.

- **Ưu điểm phụ:** Dễ xử lý phần cứng không đồng đều (*mismatched hardware*) bằng cách gán nhiều partition hơn cho các máy cấu hình mạnh.
- **Hệ thống sử dụng:** **Riak**, **Elasticsearch**, **Couchbase**, và **Voldemort**.
- **Nhược điểm & Đánh đổi:** Vì số lượng partition thường cố định ngay lúc khởi tạo hệ thống, nó chính là **trần số node tối đa** bạn có thể mở rộng. Hơn nữa, việc chọn con số này rất khó nếu kích thước dữ liệu biến động mạnh:
  - Chọn ít partition $\rightarrow$ khi dữ liệu phình to, mỗi partition trở nên khổng lồ, khiến rebalance và phục hồi sau lỗi cực chậm.
  - Chọn quá nhiều partition $\rightarrow$ mỗi partition quá nhỏ, tạo ra **chi phí quản lý (management overhead)** lớn.

### Chiến lược 2: Dynamic Partitioning (Phân mảnh động)
Với các hệ thống dùng **Key Range Partitioning**, việc ấn định cố định số partition và ranh giới ngay từ đầu rất bất tiện: nếu đoán sai phân phối dữ liệu, toàn bộ dữ liệu có thể dồn hết vào 1 partition còn các partition khác trống rỗng.

Do đó, các database theo dải khóa như **HBase** và **RethinkDB** tạo partition một cách **động (dynamic)**:
- **Tách (Split):** Khi một partition phình to vượt ngưỡng cấu hình (trên **HBase**, mặc định là **10 GB**), nó tự động tách đôi thành 2 partition, mỗi bên giữ khoảng một nửa dữ liệu — giống hệt cơ chế tách trang ở tầng trên cùng của **B-tree** ([[03 - B-Trees and Write-Ahead Log]]). Sau khi tách, một nửa có thể được chuyển sang node khác (trong HBase, việc chuyển file diễn ra qua hệ thống tệp phân tán **HDFS**).
- **Gộp (Merge):** Ngược lại, nếu xóa nhiều dữ liệu làm partition teo nhỏ dưới ngưỡng, nó được gộp lại với partition liền kề.
- **Ưu điểm:** Số lượng partition tự thích nghi theo tổng dung lượng dữ liệu: ít dữ liệu thì ít partition (giảm overhead), nhiều dữ liệu thì kích thước mỗi partition vẫn bị chặn dưới ngưỡng tối đa.
- **Nhược điểm khởi đầu (Cold Start) & Pre-splitting:** Một database mới tinh ban đầu chỉ có **duy nhất 1 partition** (vì chưa có thông tin để chia ranh giới). Cho tới khi lượng dữ liệu chạm ngưỡng split đầu tiên, **mọi lệnh ghi đổ dồn vào 1 node duy nhất** trong khi các node khác ngồi không. Để khắc phục, **HBase** và **MongoDB** hỗ trợ **pre-splitting** (cấu hình sẵn một tập partition ban đầu), nhưng với key-range thì đòi hỏi bạn phải biết trước phân phối khóa.
- *(Lưu ý: Dynamic partitioning dùng được cho cả hash partitioning — từ phiên bản **2.4**, **MongoDB** hỗ trợ tách động cho cả key-range lẫn hash partitioning).*

### Chiến lược 3: Partitioning Proportionally to Nodes (Tỷ lệ thuận với số Node)
So sánh nhanh:
- *Dynamic partitioning:* Số partition tỷ lệ thuận với **kích thước dữ liệu**.
- *Fixed number of partitions:* Kích thước mỗi partition tỷ lệ thuận với **kích thước dữ liệu**.
*(Cả hai cách trên đều có số partition độc lập với số node).*

Chiến lược thứ ba — dùng bởi **Cassandra** và **Ketama** — giữ **số lượng partition tỷ lệ thuận với số node**, tức là cấu hình **một số lượng partition cố định trên mỗi node** (mặc định trong Cassandra là **256 partitions/node**):
- Khi số node giữ nguyên và dữ liệu tăng, các partition phình to theo. Nhưng khi bạn thêm node mới, các partition lại nhỏ đi, giúp kích thước mỗi partition giữ mức ổn định.
- **Cách chia khi thêm node mới:** Node mới chọn ngẫu nhiên một số partition đang tồn tại để **chia đôi**, nhận một nửa về mình và giữ nguyên nửa còn lại ở node cũ. Nhờ số lượng lớn (256/node), sự ngẫu nhiên này trung bình hóa khá công bằng (từ **Cassandra 3.0** có thêm thuật toán phân bổ token mới giúp tránh chia lệch ngay từ đầu).
- Chiến lược này bắt buộc dùng **hash-based partitioning** và tương đồng sát nhất với định nghĩa gốc của *consistent hashing*.

---

## 4. Vận hành: Automatic vs. Manual Rebalancing

Một câu hỏi vận hành quan trọng là hệ thống nên rebalance **tự động hoàn toàn (fully automatic)** hay **có con người duyệt (manual / human-in-the-loop)**?

- **Bán tự động (Human-in-the-loop):** Các hệ thống như **Couchbase**, **Riak**, và **Voldemort** tự động tính toán và đề xuất phương án phân bổ partition mới, nhưng **yêu cầu quản trị viên xác nhận (commit)** thì mới bắt đầu dịch chuyển dữ liệu.

> [!warning] Nguy cơ Cascading Failure khi kết hợp Auto-Rebalancing và Auto-Failure Detection
> Tự động rebalance hoàn toàn giúp giảm việc cho quản trị viên nhưng rất khó lường vì rebalancing tốn rất nhiều băng thông mạng và I/O. Đặc biệt, nó cực kỳ nguy hiểm nếu kết hợp với cơ chế **tự động phát hiện lỗi (automatic failure detection)**:
> 1. Một node bị quá tải nhất thời nên phản hồi chậm.
> 2. Các node khác tưởng nhầm node đó đã chết $\rightarrow$ kích hoạt **tự động rebalance** để chuyển tải của nó sang các node khác.
> 3. Việc di chuyển dữ liệu khổng lồ ngay lúc hệ thống đang căng thẳng lại **chất thêm tải lên node đang yếu, các node khác và mạng** $\rightarrow$ làm mọi thứ tệ hơn và có thể kích hoạt **hiệu ứng sụp đổ dây chuyền (cascading failure)**.
> Vì lý do đó, giữ **con người trong vòng kiểm soát (human in the loop)** tuy chậm hơn một chút nhưng giúp ngăn chặn những thảm họa vận hành bất ngờ.

---

## 5. Liên kết mở rộng
- Trước đó: [[02 - Partitioning and Secondary Indexes]]
- Tiếp theo: [[04 - Request Routing and Parallel Query Execution]] — Sau khi rebalance xong, làm sao client biết kết nối tới node nào?
