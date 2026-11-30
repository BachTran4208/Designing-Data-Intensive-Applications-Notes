---
tags:
  - ddia
  - replication
  - single-leader
  - failover
  - replication-log
part: "Part II - Distributed Data"
chapter: "Ch05"
status: complete
aliases:
  - Single-Leader Replication
  - Leaders and Followers
  - Synchronous vs Asynchronous Replication
  - Failover
related:
  - "[[Ch05 - Replication]]"
  - "[[02 - Problems with Replication Lag]]"
  - "[[03 - Multi-Leader Replication]]"
  - "[[03 - B-Trees and Write-Ahead Log]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 01 - Leaders and Followers (Single-Leader Replication)

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Replication** (sao chép dữ liệu) giúp giữ bản sao giống nhau trên nhiều máy qua mạng để giảm độ trễ địa lý, tăng độ sẵn sàng (*high availability*) và mở rộng thông lượng đọc (*read throughput*). Mọi cái khó của replication đều nằm ở việc **xử lý dữ liệu thay đổi theo thời gian**. Giải pháp phổ biến nhất là **Single-Leader Replication**: mọi lệnh ghi bắt buộc đi qua một node duy nhất gọi là **Leader**, sau đó Leader phát luồng thay đổi xuống các **Followers** để áp dụng theo đúng thứ tự.

---

## 1. Bối cảnh & Cơ chế hoạt động của Leader-Based Replication

Mỗi node lưu trữ một bản sao của cơ sở dữ liệu được gọi là một **replica**. Khi dữ liệu liên tục thay đổi, mọi thao tác ghi bắt buộc phải được xử lý bởi tất cả các replica; nếu không, dữ liệu giữa các bản sao sẽ lệch nhau. Kiến trúc **leader-based replication** (còn gọi là *active/passive* hoặc *master–slave replication*) giải quyết bài toán này theo 3 bước như minh họa trong Figure 5-1:

![[fig-5-01.png]]
*Figure 5-1: Sao chép dựa trên Leader (master–slave replication).*

**Giải thích từng bước theo Figure 5-1:**
1. Một replica được chỉ định làm **Leader replica** (*master* hoặc *primary*). Khi **User 1234** cấu hình ảnh đại diện mới bằng lệnh ghi (`update users set picture_url = 'me-new.jpg' where user_id = 1234`), toàn bộ *read-write queries* bắt buộc phải gửi tới **Leader replica** để ghi xuống bộ lưu trữ cục bộ của nó trước.
2. Các replica còn lại được gọi là **Follower replicas** (*read replicas*, *slaves*, *secondaries* hoặc *hot standbys*). Ngay khi ghi cục bộ xong, Leader gửi sự kiện thay đổi dữ liệu (**Data change**: `table: users`, `primary key: 1234`, `column: picture_url`, `old_value: me-old.jpg`, `new_value: me-new.jpg`, `transaction: 987654321`) qua **Replication streams** tới tất cả Followers. Mỗi Follower đọc luồng log này và cập nhật bản sao cục bộ theo **đúng thứ tự** đã xử lý trên Leader.
3. Khi **User 2345** muốn xem trang cá nhân của User 1234 (`select * from users where user_id = 1234`), các *read-only queries* có thể đọc từ Leader hoặc bất kỳ **Follower replica** nào — nhưng Followers hoàn toàn chỉ đọc (*read-only*) đối với client.

Chế độ này có mặt sẵn trong hầu hết các RDBMS (PostgreSQL từ 9.0, MySQL, Oracle Data Guard, SQL Server AlwaysOn Availability Groups), nhiều hệ thống NoSQL (MongoDB, RethinkDB, Espresso), và cả message brokers phân tán như **Apache Kafka** hay RabbitMQ HA queues.

---

## 2. Synchronous vs. Asynchronous Replication

Một quyết định cấu hình mang tính sống còn là việc sao chép từ Leader sang Followers diễn ra **đồng bộ (synchronous)** hay **bất đồng bộ (asynchronous)**. Figure 5-2 mô tả một hệ thống kết hợp cả hai cơ chế này theo dòng thời gian từ trái sang phải:

![[fig-5-02.png]]
*Figure 5-2: Leader-based replication với một follower đồng bộ (Follower 1) và một follower bất đồng bộ (Follower 2).*

**Giải thích từng bước theo Figure 5-2:**
- **User 1234** gửi lệnh `update users set picture_url = 'me-new.jpg' where user_id = 1234` tới **Leader**.
- **Sao chép tới `Follower 1` là đồng bộ (Synchronous):** Leader chuyển `data change` tới `Follower 1` và phải **chờ (`waiting for follower's ok`)** cho tới khi `Follower 1` xác nhận `ok` đã nhận được lệnh ghi rồi mới báo `ok` thành công cho User 1234 (và công khai dữ liệu mới cho các client khác).
- **Sao chép tới `Follower 2` là bất đồng bộ (Asynchronous):** Leader gửi `data change` đi nhưng **không chờ phản hồi `ok`** từ `Follower 2` mà trả lời User 1234 ngay khi `Follower 1` xong. Trên hình, mũi tên dài của `Follower 2` cho thấy nó xử lý xong trễ hơn rất nhiều (*substantial delay*).

### Đánh đổi sống còn giữa Synchronous và Asynchronous
- **Synchronous Replication:** Đảm bảo Follower chắc chắn có bản sao cập nhật nhất khớp với Leader; nếu Leader đột ngột sập, dữ liệu vẫn còn nguyên trên Follower. **Nhược điểm chí mạng:** Nếu Follower đồng bộ không phản hồi (do crash, nghẽn mạng...), Leader phải **chặn (block) toàn bộ mọi lệnh ghi** và chờ đợi. Do đó, việc cấu hình *tất cả* followers đều đồng bộ là bất khả thi trong thực tế — chỉ cần một node sập là cả hệ thống tê liệt. Trong thực tế, người ta dùng cấu hình **semi-synchronous**: chọn đúng **1 follower đồng bộ** và các follower còn lại bất đồng bộ (nếu follower đồng bộ sập, một follower bất đồng bộ khác sẽ được đôn lên thay thế), đảm bảo dữ liệu luôn tồn tại trên ít nhất 2 node.
- **Asynchronous Replication (Phổ biến nhất):** Dù làm suy yếu tính bền vững (*durability* — nếu Leader sập không thể cứu vãn, mọi lệnh ghi chưa kịp chép sang followers sẽ **mất vĩnh viễn** ngay cả khi đã báo `ok` cho client), cấu hình hoàn toàn bất đồng bộ giúp Leader tiếp tục nhận ghi không gián đoạn ngay cả khi mọi follower đều bị trễ hàng phút (nhất là khi có nhiều followers phân tán địa lý). *(Các nghiên cứu như **Chain Replication** — triển khai trong Microsoft Azure Storage — cố gắng dung hòa hiệu năng và không mất dữ liệu).*

---

## 3. Thiết lập Follower mới & Xử lý Sự cố Node (Node Outages)

### 3.1 Thiết lập Follower mới không Downtime (Setting Up New Followers)
Copy thẳng các file dữ liệu từ Leader sang Follower mới thường thất bại vì dữ liệu đang thay đổi liên tục nên bản copy sẽ bị lệch thời điểm. Để tránh khóa toàn bộ DB làm mất availability, quy trình chuẩn gồm 4 bước:
1. Tạo một **consistent snapshot** của Leader tại một thời điểm xác định (không khóa toàn bộ DB, ví dụ dùng `innobackupex` cho MySQL).
2. Copy snapshot đó sang node Follower mới.
3. Follower kết nối tới Leader và xin toàn bộ thay đổi kể từ vị trí chính xác mà snapshot được chụp — vị trí này gọi là **log sequence number** (PostgreSQL) hoặc **binlog coordinates** (MySQL).
4. Khi Follower xử lý xong phần tồn đọng (*backlog*) đó, nó đã bắt kịp (*caught up*) và tiếp tục nhận luồng thay đổi thời gian thực.

### 3.2 Xử lý Follower sập: Catch-up Recovery
Mỗi Follower lưu trên đĩa cục bộ một log các thay đổi đã nhận từ Leader. Khi Follower crash hoặc mất mạng rồi khởi động lại, nó tra log cục bộ để biết giao dịch cuối cùng đã xử lý trước khi sập, rồi kết nối lại với Leader xin bù toàn bộ thay đổi phát sinh trong thời gian gián đoạn.

### 3.3 Xử lý Leader sập: Failover và những cái bẫy chết người
Khi Leader sập, hệ thống phải thực hiện **failover**: đôn một Follower lên làm Leader mới, cấu hình lại client gửi lệnh ghi tới Leader mới, và chuyển các Follower còn lại sang đọc từ Leader mới. Một quy trình **automatic failover** gồm 3 bước:
1. **Phát hiện Leader chết:** Không có cách nào chắc chắn 100% phân biệt máy chết hay chỉ đứt mạng, nên hệ thống dùng **timeout** (ví dụ không phản hồi heartbeat trong 30 giây thì coi như chết).
2. **Chọn Leader mới:** Qua bầu chọn (*election*) bởi đa số các replica còn lại, hoặc do một controller node chỉ định. Ứng viên tốt nhất là replica có dữ liệu mới nhất từ Leader cũ để giảm mất mát dữ liệu (đây là bài toán đồng thuận ở [[Ch09 - Consistency and Consensus]]).
3. **Cấu hình lại hệ thống:** Chuyển hướng traffic ghi của client và ép Leader cũ (nếu sống lại) phải giáng cấp thành Follower.

> [!warning] Những kịch bản thảm họa khi Failover
> - **Mất dữ liệu và Lệch khóa chính (Sự cố GitHub):** Với asynchronous replication, Leader mới có thể thiếu các lệnh ghi cuối cùng của Leader cũ. Khi Leader cũ sống lại, các lệnh ghi chưa kịp replicate của nó thường bị **vứt bỏ (discarded)**. Trong một sự cố nổi tiếng tại **GitHub**, một MySQL follower bị trễ được đôn lên làm Leader mới; bộ đếm `auto_increment` của nó thấp hơn Leader cũ nên đã **cấp trùng lại các primary key** mà Leader cũ từng cấp — và vì các primary key này cũng được dùng bên Redis, sự lệch pha giữa MySQL và Redis đã làm **rò rỉ dữ liệu riêng tư sang nhầm người dùng**!
> - **Split Brain (Hai Leader cùng lúc):** Trong các lỗi chia cắt mạng ([[Ch08 - The Trouble with Distributed Systems]]), hai node có thể cùng tin mình là Leader và đều nhận ghi độc lập, gây mất hoặc hỏng dữ liệu nghiêm trọng. Nhiều hệ thống dùng cơ chế **fencing / STONITH** (*Shoot The Other Node In The Head*) để tắt cưỡng bức một node khi phát hiện 2 leader — nhưng nếu thiết kế cẩu thả, cả hai node đều có thể bị tắt sạch.
> - **Đánh đổi Timeout:** Timeout quá dài $\rightarrow$ phục hồi chậm; timeout quá ngắn $\rightarrow$ dễ kích hoạt failover oan khi hệ thống chỉ bị nghẽn mạng hoặc tăng tải đột biến (khiến hệ thống đang quá tải càng sụp đổ nhanh hơn). Vì thế, nhiều đội vận hành vẫn chọn **manual failover**.

---

## 4. Triển khai Replication Logs dưới nắp ca-pô (Under the Hood)

1. **Statement-based Replication:** Leader ghi lại mọi câu lệnh SQL (`INSERT`, `UPDATE`, `DELETE`) và gửi sang Followers để chạy lại. **Dễ gãy** với các hàm bất định (`NOW()`, `RAND()`), cột `auto_increment` hoặc `UPDATE ... WHERE` phụ thuộc thứ tự thực thi song song, và triggers/stored procedures có side-effects. MySQL (trước bản 5.1) từng dùng mặc định nhưng nay tự chuyển sang row-based nếu phát hiện bất định; **VoltDB** vẫn dùng nhưng bắt buộc mọi transaction phải hoàn toàn tất định (*deterministic*).
2. **Write-Ahead Log (WAL) Shipping:** Tận dụng chính file WAL/log vật lý của storage engine ([[03 - B-Trees and Write-Ahead Log]]) gửi thẳng qua mạng sang Followers (dùng trong **PostgreSQL, Oracle**). **Nhược điểm lớn:** WAL mô tả thay đổi ở tầng byte vật lý trên từng disk block, nên **gắn chặt với phiên bản storage engine** — không thể chạy Leader và Follower ở hai phiên bản phần mềm khác nhau $\rightarrow$ nâng cấp database buộc phải có downtime thay vì zero-downtime rolling upgrade.
3. **Logical (Row-based) Log Replication:** Tách biệt định dạng replication log khỏi cấu trúc vật lý của storage engine, mô tả thay đổi ở mức **từng dòng (row granularity)** (giá trị các cột mới khi insert; primary key hoặc toàn bộ cột cũ khi delete; định danh dòng + cột thay đổi khi update). Ví dụ: **MySQL binlog** (chế độ row-based). Nhờ tách rời khỏi storage engine, nó dễ dàng tương thích ngược cho **zero-downtime upgrades** và rất dễ cho các ứng dụng ngoài parse để đẩy sang Data Warehouse hoặc xây dựng chỉ mục tìm kiếm (**Change Data Capture — CDC**, [[Ch11 - Stream Processing]]).
4. **Trigger-based Replication:** Đẩy logic replication lên tầng ứng dụng bằng cách đăng ký *database triggers* ghi nhận thay đổi vào một bảng phụ để tiến trình ngoài đọc và đồng bộ (như **Databus** cho Oracle, **Bucardo** cho Postgres, hoặc **Oracle GoldenGate** đọc log). Chi phí cao và dễ lỗi hơn nhưng cực kỳ linh hoạt (chỉ replicate một phần dữ liệu, đồng bộ giữa 2 loại DB khác nhau, hoặc chèn logic xử lý xung đột).
