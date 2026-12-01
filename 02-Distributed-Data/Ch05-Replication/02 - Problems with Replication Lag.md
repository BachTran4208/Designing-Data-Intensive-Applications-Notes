---
tags:
  - ddia
  - replication
  - replication-lag
  - eventual-consistency
  - consistency-models
part: "Part II - Distributed Data"
chapter: "Ch05"
status: complete
aliases:
  - Replication Lag
  - Eventual Consistency
  - Read-Your-Writes
  - Monotonic Reads
  - Consistent Prefix Reads
related:
  - "[[Ch05 - Replication]]"
  - "[[01 - Leaders and Followers (Single-Leader Replication)]]"
  - "[[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]"
  - "[[Ch06 - Partitioning]]"
  - "[[Ch07 - Transactions]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
---

# 02 - Problems with Replication Lag

> [!important] Core Principle (Nguyên lý cốt lõi)
> Để mở rộng khả năng chịu tải đọc (*read-scaling architecture*), các ứng dụng thường tạo nhiều Followers và phân tán truy vấn đọc sang đó với **asynchronous replication**. Điều này dẫn tới **Eventual Consistency**: nếu có độ trễ sao chép (**replication lag** — vài giây đến vài phút khi hệ thống quá tải hoặc lỗi mạng), người dùng đọc từ Follower sẽ gặp phải 3 hiện tượng dị thường (*anomalies*) nghiêm trọng đòi hỏi các cam kết nhất quán yếu (*session guarantees*): **Read-after-write**, **Monotonic reads**, và **Consistent prefix reads**.

---

## 1. Bối cảnh: Read-Scaling Architecture & Eventual Consistency

Với các ứng dụng web có tỷ lệ đọc áp đảo ghi (*read-heavy*), kiến trúc mở rộng phổ biến là dùng Leader-based replication và thêm thật nhiều Followers để chia tải đọc. Tuy nhiên, kiến trúc này **chỉ khả thi với asynchronous replication** (vì nếu đồng bộ với hàng chục followers, chỉ 1 node chết sẽ làm sập toàn bộ thao tác ghi).

Hệ quả là khi đọc từ một asynchronous follower bị trễ so với Leader, người dùng có thể thấy dữ liệu cũ. Sự bất nhất quán này chỉ mang tính tạm thời — nếu ngừng ghi và chờ một lát, các followers sẽ bắt kịp Leader (*eventually consistent*). Dù thuật ngữ **"eventually"** rất mơ hồ (không có giới hạn trên cho độ trễ replication lag), trong vận hành bình thường lag chỉ vài mili-giây; nhưng khi hệ thống chạy gần ngưỡng tải hoặc có sự cố mạng, **replication lag có thể vọt lên vài giây hoặc vài phút**, gây ra 3 lỗi trải nghiệm thực tế sau.

---

## 2. Read-After-Write Consistency (Reading Your Own Writes)

Khi người dùng vừa gửi dữ liệu mới (ví dụ đăng một bình luận) lên Leader và tải lại trang ngay lập tức, yêu cầu đọc có thể bị điều hướng sang một Follower chưa kịp nhận dữ liệu đó — khiến người dùng tưởng rằng dữ liệu mình vừa nhập đã bị mất sạch (Figure 5-3):

![[fig-5-03.png]]
*Figure 5-3: Người dùng thực hiện một lệnh ghi, ngay sau đó đọc từ một bản sao bị cũ (stale replica).*

**Giải thích từng bước theo Figure 5-3:**
- **User 1234** gửi lệnh `insert into comments (author, reply_to, message) values (1234, 55555, 'Sounds good!')` tới **Leader**, và Leader trả về `insert ok` ngay lập tức (replication bất đồng bộ).
- Leader phát lệnh `insert into comments...` tới `Follower 1` (nhanh) và `Follower 2` (chậm hơn nhiều).
- Ngay sau đó, User 1234 tải lại trang với lệnh `select * from comments where reply_to = 55555` và bị điều hướng vào **`Follower 2`** — trước khi thông điệp `insert into comments...` kịp tới `Follower 2`! Kết quả trả về cho User 1234 là **`no results!`**.

Để ngăn chặn hiện tượng này, ta cần **Read-after-write consistency** (*read-your-writes consistency*): cam kết rằng nếu người dùng tải lại trang, họ **luôn nhìn thấy mọi cập nhật do chính họ vừa gửi lên** (không hứa hẹn gì về dữ liệu của người khác).

### Các kỹ thuật triển khai Read-After-Write Consistency
1. **Đọc từ Leader đối với dữ liệu chính chủ có thể sửa:** Ví dụ trên mạng xã hội, chỉ chủ nhân mới sửa được trang cá nhân của mình $\rightarrow$ luôn đọc profile của chính user đó từ **Leader**, còn profile của người khác đọc từ **Follower**.
2. **Đọc từ Leader trong một khoảng thời gian sau khi ghi:** Nếu hầu hết mọi thứ đều có thể bị user sửa, cách trên sẽ vô hiệu hóa read-scaling. Thay vào đó, theo dõi thời điểm ghi cuối cùng của user và trong vòng **1 phút** sau đó, mọi lệnh đọc của user đó đều đẩy về Leader (hoặc giám sát replication lag để loại bỏ các follower trễ quá 1 phút), sau 1 phút đó coi như dữ liệu đã đủ thời gian đồng bộ sang các follower, hệ thống quay lại cho phép **đọc từ follower** để chia tải.
3. **Client nhớ Logical Timestamp của lần ghi cuối:** Client lưu lại mốc thời gian logic (như *log sequence number*) của lần ghi gần nhất và gửi kèm theo request đọc; bất kỳ replica nào phục vụ request phải cập nhật ít nhất tới mốc đó (nếu chưa tới thì chuyển sang replica khác hoặc chờ bắt kịp). *(Nếu dùng đồng hồ vật lý hệ thống thì việc đồng bộ đồng hồ là tối quan trọng — xem [[Ch08 - The Trouble with Distributed Systems]])*.
4. **Độ phức tạp đa thiết bị (Cross-device) & Đa Datacenter:** Nếu user đăng bài bằng máy tính (mạng cáp quang) rồi mở điện thoại (mạng 4G) kiểm tra ngay, thiết bị thứ 2 không hề biết timestamp ghi trên thiết bị thứ 1 $\rightarrow$ metadata về lần ghi cuối phải lưu tập trung, và kết nối từ mọi thiết bị của cùng một user có thể phải định tuyến về cùng một datacenter chứa Leader.

---

## 3. Monotonic Reads (Đọc đơn điệu — Không thấy thời gian đi lùi)

Hiện tượng dị thường thứ hai xảy ra khi một người dùng thực hiện **nhiều lần đọc liên tiếp trên các replicas khác nhau** (ví dụ mỗi lần F5 tải lại trang, load balancer trỏ vào một server ngẫu nhiên), dẫn đến cảm giác **thời gian bị quay ngược lại** (Figure 5-4):

![[fig-5-04.png]]
*Figure 5-4: Người dùng đọc từ một bản sao mới trước, rồi đọc từ một bản sao cũ sau — thời gian có vẻ như đi lùi.*

**Giải thích từng bước theo Figure 5-4:**
- **User 1234** thêm một bình luận mới lên **Leader** (`insert ok`), bình luận này nhanh chóng sao chép tới **`Follower 1`** nhưng mất rất lâu mới tới **`Follower 2`**.
- **User 2345** thực hiện truy vấn `select * from comments where reply_to = 55555` lần thứ nhất vào **`Follower 1`** $\rightarrow$ nhận được **`1 result`** (thấy bình luận của User 1234).
- Ngay sau đó, User 2345 chạy lại đúng câu truy vấn đó lần thứ hai nhưng bị trỏ sang **`Follower 2`** (nơi gói tin `insert` vẫn chưa tới) $\rightarrow$ nhận về **`no results!`** — bình luận vừa hiện ra bỗng dưng biến mất!

**Monotonic reads** là cam kết nằm giữa *eventual consistency* và *strong consistency*: nó không đảm bảo bạn luôn đọc được dữ liệu mới nhất, nhưng đảm bảo rằng **nếu một người dùng đọc nhiều lần liên tiếp, họ sẽ không bao giờ nhìn thấy thời gian đi lùi** (không bao giờ đọc thấy dữ liệu cũ hơn sau khi đã đọc thấy dữ liệu mới hơn).
- **Cách triển khai:** Đảm bảo mỗi user **luôn đọc từ cùng một replica cố định** (ví dụ chọn replica dựa trên `hash(user_id)` thay vì chọn ngẫu nhiên — và chỉ chuyển sang replica khác nếu replica đó sập).

---

## 4. Consistent Prefix Reads (Đọc tiền tố nhất quán — Bảo toàn Quan hệ Nhân quả)

Hiện tượng thứ ba xảy ra khi replication lag làm **đảo lộn quan hệ nhân quả (causality)** giữa các sự kiện. Xét đoạn đối thoại giữa Mr. Poons và Mrs. Cake trong Figure 5-5:

![[fig-5-05.png]]
*Figure 5-5: Nếu một số partition được sao chép chậm hơn partition khác, người quan sát có thể thấy câu trả lời trước khi thấy câu hỏi.*

**Giải thích từng bước theo Figure 5-5:**
- **Mr. Poons** hỏi: *"How far into the future can you see, Mrs. Cake?"* — câu hỏi được ghi vào **`Partition 1 Leader`** (chậm sao chép sang `Partition 1 Follower`).
- **Mrs. Cake** nghe được câu hỏi và trả lời: *"About ten seconds usually, Mr. Poons."* — câu trả lời được ghi vào **`Partition 2 Leader`** (sao chép rất nhanh sang `Partition 2 Follower`).
- Một người thứ ba (**Observer**) đọc qua các Followers: người này nhận được câu trả lời từ `Partition 2 Follower` **trước**, rồi mới nhận được câu hỏi từ `Partition 1 Follower` **sau**! Nhìn vào màn hình, Observer tưởng rằng Mrs. Cake có năng lực ngoại cảm trả lời trước khi Mr. Poons kịp đặt câu hỏi.

**Consistent prefix reads** cam kết rằng: *nếu một chuỗi các lệnh ghi xảy ra theo một thứ tự nhất định, thì bất kỳ ai đọc các lệnh ghi đó cũng sẽ thấy chúng xuất hiện theo đúng thứ tự đó*. Đây là bài toán đặc biệt nan giải trong các **cơ sở dữ liệu phân mảnh (partitioned / sharded databases)** ([[Ch06 - Partitioning]]), nơi các partition hoạt động độc lập không có thứ tự toàn cục (*global ordering*).
- **Giải pháp:** Đảm bảo mọi lệnh ghi có liên hệ nhân quả với nhau được **ghi vào cùng một partition**; hoặc sử dụng các thuật toán theo dõi tường minh quan hệ phụ thuộc nhân quả (*version vectors* — xem [[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]).

---

## 5. Giải pháp tổng thể: Transactions
Việc tự xử lý các lỗi replication lag bằng code ứng dụng (như đẩy đọc về Leader hay hash `user_id`) rất phức tạp và dễ sai sót. Đó là lý do **Transactions** ([[Ch07 - Transactions]]) ra đời: để cơ sở dữ liệu đứng ra gánh vác các cam kết mạnh mẽ hơn, giúp code ứng dụng trở nên đơn giản và an toàn hơn. *(Dù nhiều hệ thống phân tán từng từ bỏ distributed transactions vì cho rằng chúng quá đắt đỏ về hiệu năng và độ sẵn sàng, Chương 7 và Chương 9 sẽ chứng minh bức tranh tinh tế hơn nhiều).*
