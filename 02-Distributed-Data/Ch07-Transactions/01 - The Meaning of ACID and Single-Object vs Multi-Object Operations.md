---
tags:
  - ddia
  - transactions
  - acid
  - atomicity
  - isolation
  - durability
part: "Part II - Distributed Data"
chapter: "Ch07"
status: complete
aliases:
  - ACID
  - Atomicity
  - Isolation
  - Durability
  - Single-Object vs Multi-Object Operations
related:
  - "[[Ch07 - Transactions]]"
  - "[[02 - Weak Isolation Levels (Read Committed and Snapshot Isolation)]]"
  - "[[03 - B-Trees and Write-Ahead Log]]"
  - "[[04 - Leaderless Replication (Dynamo-Style)]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 01 - The Meaning of ACID and Single-Object vs Multi-Object Operations

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Transaction** (giao dịch) là một lớp trừu tượng hóa giúp lập trình viên gom nhiều thao tác đọc và ghi thành một đơn vị logic duy nhất: hoặc **toàn bộ thành công (`commit`)**, hoặc **toàn bộ thất bại (`abort` / `rollback`)**. Nhờ đó, ứng dụng không phải tự xử lý các lỗi nửa vời (*partial failures*) và các xung đột đồng thời phức tạp. Tuy nhiên, thuật ngữ **ACID** trong thực tế bị thương mại hóa và hiểu rất khác nhau giữa các hệ quản trị cơ sở dữ liệu — đặc biệt là chữ **I (Isolation)**.

---

## 1. Bối cảnh: Tại sao cần Transactions?

Trong thực tế vận hành các hệ thống dữ liệu, vô số sự cố có thể xảy ra bất kỳ lúc nào:
- Phần mềm hoặc phần cứng cơ sở dữ liệu sập ngay giữa chừng một thao tác ghi.
- Ứng dụng bị crash khi mới thực hiện được một nửa chuỗi thao tác.
- Kết nối mạng bất ngờ bị đứt giữa ứng dụng và database, hoặc giữa các node database với nhau.
- Nhiều client ghi vào database cùng lúc, ghi đè mất dữ liệu của nhau.
- Client đọc phải dữ liệu vô nghĩa vì nó mới chỉ được cập nhật một phần.
- Các *race condition* giữa các client gây ra những lỗi logic khó lường.

Hầu hết các cơ sở dữ liệu quan hệ ngày nay (MySQL, PostgreSQL, Oracle, SQL Server...) đều triển khai transaction theo phong cách của **IBM System R (1975)** — hệ quản trị SQL đầu tiên. Đến cuối thập niên 2000, làn sóng **NoSQL** nổi lên với mục tiêu cải thiện mô hình dữ liệu và tích hợp sẵn replication ([[Ch05 - Replication]]) cùng partitioning ([[Ch06 - Partitioning]]). Nhiều hệ thống NoSQL đã loại bỏ hoàn toàn transaction hoặc định nghĩa lại nó với các đảm bảo yếu hơn rất nhiều, tạo ra hai luồng quan điểm cực đoan: một bên cho rằng transaction là "kẻ thù của khả năng mở rộng (*scalability*)", bên kia lại coi transaction là điều kiện bắt buộc cho mọi dữ liệu quan trọng. Thực tế nằm ở giữa: như mọi lựa chọn kỹ thuật khác, transaction có những đánh đổi riêng mà ta cần hiểu tận gốc.

---

## 2. Giải phẫu chữ ACID (Härder & Reuter, 1983)

Năm 1983, Theo Härder và Andreas Reuter đặt ra từ viết tắt **ACID** (**Atomicity, Consistency, Isolation, Durability**) nhằm chuẩn hóa thuật ngữ về cơ chế chịu lỗi (*fault-tolerance*) trong cơ sở dữ liệu. Tuy nhiên, ngày nay "tuân thủ ACID" (*ACID compliant*) phần lớn đã trở thành một thuật ngữ marketing mơ hồ, vì mỗi database triển khai mỗi kiểu (những hệ thống không đạt chuẩn ACID đôi khi được gọi là **BASE** — *Basically Available, Soft state, Eventual consistency*, một khái niệm còn mù mờ hơn nữa).

### A — Atomicity (Tính nguyên tử / Khả năng hủy bỏ)
Trong lập trình đa luồng (*multi-threaded programming*), *atomic* có nghĩa là không một luồng nào khác có thể nhìn thấy kết quả dở dang của một thao tác. Ngược lại, **trong ngữ cảnh ACID, Atomicity KHÔNG nói về tính đồng thời (*concurrency*)** (việc đó thuộc về chữ I).

ACID Atomicity mô tả điều gì xảy ra nếu một client muốn thực hiện nhiều lệnh ghi, nhưng một sự cố xảy ra giữa chừng (process crash, đứt mạng, đầy đĩa, vi phạm ràng buộc toàn vẹn...):
- Toàn bộ transaction sẽ bị hủy (**abort**) và database phải loại bỏ hoặc hoàn tác (**discard / undo**) mọi lệnh ghi đã thực hiện trước đó trong transaction này.
- Nhờ vậy, nếu transaction bị abort, ứng dụng có thể chắc chắn 100% rằng chưa có gì bị thay đổi và **có thể thử lại (retry) một cách an toàn** mà không lo bị lặp dữ liệu. Kleppmann nhận xét rằng từ **Abortability** (khả năng hủy bỏ) thực chất diễn tả đúng bản chất hơn là *Atomicity*.

### C — Consistency (Tính nhất quán — Thuật ngữ bị lạm dụng nhất)
Từ *consistency* trong hệ thống phân tán bị quá tải với ít nhất **4 nghĩa hoàn toàn khác nhau**:
1. *Replica consistency / Eventual consistency* trong sao chép bất đồng bộ ([[02 - Problems with Replication Lag]]).
2. *Consistent hashing* trong phân mảnh dữ liệu ([[Ch06 - Partitioning]]).
3. *Linearizability* trong định lý CAP ([[Ch09 - Consistency and Consensus]]).
4. **ACID Consistency:** Khái niệm thuộc về **tầng ứng dụng** rằng database đang ở trong một "trạng thái hợp lệ" thỏa mãn các **bất biến (*invariants*)** (ví dụ: trong hệ thống kế toán, tổng nợ và tổng có trên mọi tài khoản phải luôn cân bằng).

> [!warning] Chữ C thực chất không thuộc về Database
> **Atomicity, Isolation và Durability là thuộc tính của database**, còn **Consistency (theo nghĩa ACID) là thuộc tính của ứng dụng**. Nếu bạn viết code ghi dữ liệu sai làm vi phạm bất biến nghiệp vụ (ngoài một số ràng buộc cơ bản như `FOREIGN KEY` hay `UNIQUE`), database không thể ngăn cản bạn. Joe Hellerstein từng nhận xét rằng chữ C được "ném vào để ghép cho đủ từ viết tắt ACID" chứ ban đầu không được coi là trọng tâm.

### I — Isolation (Tính cô lập)
Khi nhiều client cùng truy cập và ghi vào cùng một bản ghi, lỗi đồng thời (*race condition*) sẽ xảy ra. Hình dưới minh họa kịch bản kinh điển khi hai client cùng tăng một bộ đếm (*counter*) từ `42`:

![[fig-7-01.png]]
*Figure 7-1: Một race condition giữa hai client cùng tăng một bộ đếm (counter) song song.*

**Giải thích từng bước theo Figure 7-1:**
1. **User 1** gửi `get counter` tới **Database** và nhận về giá trị `42`.
2. Ngay trước khi User 1 ghi kết quả mới, **User 2** cũng gửi `get counter` và nhận về `42`.
3. **User 1** tự tính `[42 + 1 = 43]` và gửi `set counter = 43`, Database trả về `ok`.
4. **User 2** cũng tính `[42 + 1 = 43]` dựa trên giá trị cũ vừa đọc và gửi `set counter = 43`, Database trả về `ok`.
5. **Hệ quả:** Dù có 2 lượt tăng, giá trị cuối cùng lại là **`43`** thay vì **`44`**.

Trong sách giáo khoa kinh điển, **Isolation** được định nghĩa lý tưởng là **Serializability** (tính tuần tự hóa): mỗi transaction có thể giả định rằng nó là transaction duy nhất đang chạy trên toàn bộ database; kết quả cuối cùng sau khi commit giống hệt như thể các transaction chạy nối tiếp nhau từng cái một.

Tuy nhiên, trong thực tế, *serializable isolation* ít được dùng vì chi phí hiệu năng cao. Một số hệ quản trị phổ biến như **Oracle 11g** thậm chí không triển khai nó: mức cô lập mang tên `"serializable"` của Oracle thực chất chỉ là **Snapshot Isolation** — một cam kết yếu hơn (chi tiết ở [[02 - Weak Isolation Levels (Read Committed and Snapshot Isolation)]]).

### D — Durability (Tính bền vững)
**Durability** là lời hứa rằng một khi transaction đã `commit` thành công, dữ liệu đã ghi sẽ không bao giờ bị quên, ngay cả khi có lỗi phần cứng hoặc sập database:
- Trên **single-node database**: thường đồng nghĩa với việc ghi dữ liệu xuống bộ nhớ bất khả biến (HDD, SSD) kết hợp với **Write-Ahead Log (WAL)** (xem [[03 - B-Trees and Write-Ahead Log]]) để phục hồi nếu cấu trúc trên đĩa bị hỏng.
- Trên **replicated database**: thường đồng nghĩa với việc dữ liệu đã được sao chép thành công sang một số lượng node nhất định trước khi báo commit cho client.

> [!warning] Không có Durability tuyệt đối (8 rủi ro thực tế từ DDIA)
> - **Ghi đĩa đơn lẻ:** Nếu máy chết, dữ liệu chưa mất nhưng không thể truy cập cho đến khi sửa máy hoặc tháo đĩa lắp sang máy khác.
> - **Lỗi tương quan (*Correlated fault*):** Mất điện diện rộng hoặc bug làm sập tất cả các replica cùng lúc sẽ xóa sạch dữ liệu chỉ nằm trên RAM (vì vậy in-memory database vẫn cần ghi đĩa).
> - **Sao chép bất đồng bộ (*Async replication*):** Các lệnh ghi mới nhất có thể bị mất nếu Leader sập trước khi đẩy log sang Follower.
> - **Lỗi SSD & Firmware:** Khi mất điện đột ngột, ngay cả lệnh `fsync` trên SSD đôi khi cũng vi phạm cam kết vì bug firmware.
> - **Tương tác Storage Engine – Filesystem:** Các bug tinh vi giữa tầng lưu trữ và hệ điều hành có thể làm hỏng file trên đĩa sau sự cố crash.
> - **Hỏng dữ liệu âm thầm (*Silent corruption*):** Dữ liệu trên đĩa bị hỏng dần mà không bị phát hiện; nếu kéo dài, cả replica và bản backup mới cũng bị lây nhiễm theo.
> - **Tỉ lệ hỏng block của SSD:** Nghiên cứu cho thấy **30% đến 80%** ổ SSD phát sinh ít nhất một *bad block* trong **4 năm đầu vận hành** (ổ HDD cơ có tỉ lệ bad sector thấp hơn nhưng tỉ lệ chết toàn bộ ổ cao hơn).
> - **SSD mất điện lâu ngày:** Nếu ngắt nguồn điện hoàn toàn, SSD có thể bắt đầu mất dữ liệu chỉ sau **vài tuần** tùy vào nhiệt độ môi trường.
>
> **Kết luận:** Không có kỹ thuật đơn lẻ nào đảm bảo bền vững 100%; cần kết hợp đồng thời ghi đĩa, sao chép sang máy ở xa và sao lưu định kỳ (*backups*).

---

## 3. Thao tác Đơn đối tượng (Single-Object) vs. Đa đối tượng (Multi-Object)

Khi cần cập nhật nhiều bản ghi/tài liệu cùng lúc để giữ chúng đồng bộ, ta cần **multi-object transactions**. Hãy xét ví dụ ứng dụng email có bảng `emails` và một bộ đếm phi chuẩn hóa (`mailboxes.unread`) để tránh chạy `SELECT COUNT(*)` chậm chạp:

### Vi phạm Isolation (Dirty Read) — Figure 7-2

![[fig-7-02.png]]
*Figure 7-2: Vi phạm tính cô lập: một transaction đọc dữ liệu chưa commit của transaction khác ("dirty read").*

**Giải thích từng bước theo Figure 7-2:**
1. **User 1** thực hiện bước đầu tiên: `insert into emails (recipient_id, body, unread_flag) values(2, 'Hello', true)` và nhận `ok`.
2. Trước khi User 1 kịp cập nhật bộ đếm, **User 2** chạy `select body, unread_flag from emails where recipient_id = 2 limit 50` và nhìn thấy `('Hello', true)` (một email chưa đọc).
3. Ngay sau đó, **User 2** chạy `select unread from mailboxes where recipient_id = 2` và nhận về giá trị **`0`** — cực kỳ phi lý!
4. Chỉ sau đó **User 1** mới chạy `update mailboxes set unread = unread + 1 where recipient_id = 2` và nhận `ok`.
5. **Bài học:** Nếu có **Isolation**, User 2 sẽ thấy hoặc là *cả email mới lẫn bộ đếm đã tăng*, hoặc là *không thấy cả hai*, chứ không bao giờ thấy trạng thái nửa vời.

### Vai trò của Atomicity khi gặp lỗi — Figure 7-3

![[fig-7-03.png]]
*Figure 7-3: Atomicity đảm bảo nếu xảy ra lỗi, mọi lệnh ghi trước đó của transaction đều bị hoàn tác để tránh trạng thái bất nhất.*

**Giải thích từng bước theo Figure 7-3:**
1. **User 1** chạy `insert into emails (recipient_id, body, unread_flag) values(2, 'Hello', true)` và nhận `ok`.
2. **User 1** chạy tiếp `update mailboxes set unread = unread + 1 where recipient_id = 2`, nhưng **Database gặp sự cố** (biểu tượng vụ nổ) và trả về `error or timeout`.
3. Nếu không có Atomicity, email đã nằm trong hộp thư nhưng `unread` vẫn là `0`. Với **atomic transaction**, thao tác `insert into emails` trước đó sẽ bị **rollback**, giữ cho hai bảng đồng bộ.

### Cách nhóm thao tác & Giới hạn của Single-Object Operations
- **Trong RDBMS:** Thường gắn các câu lệnh giữa `BEGIN TRANSACTION` và `COMMIT` vào chung một **kết nối TCP** của client (nhược điểm: nếu kết nối TCP đứt ngay sau khi client gửi `COMMIT` nhưng trước khi nhận ACK, client không biết transaction đã commit hay chưa — vấn đề này đòi hỏi transaction ID độc lập với kết nối TCP, sẽ bàn ở Chương 12).
- **Trong nhiều NoSQL:** Dù có API `multi-put` cập nhật nhiều key một lúc, nó thường không có ngữ nghĩa transaction: có thể thành công ở key này và thất bại ở key khác.
- **Single-object atomicity & isolation:** Hầu như mọi storage engine đều cố gắng đảm bảo nguyên tử và cô lập cho **một đối tượng đơn lẻ** trên một node (ví dụ: tránh ghi đứt đoạn 10 KB của file JSON 20 KB, hoặc trộn lẫn dữ liệu cũ/mới khi mất điện). Nhiều hệ thống còn hỗ trợ *atomic increment* hoặc *compare-and-set (CAS)* và quảng cáo là *"lightweight transactions"* hay *"ACID"*, nhưng theo đúng nghĩa, transaction phải nhóm được nhiều thao tác trên nhiều đối tượng.

### Ba kịch bản thực tế BẮT BUỘC cần Multi-Object Transactions
1. **Mô hình quan hệ (Relational) & Đồ thị (Graph):** Khi chèn nhiều bản ghi có khóa ngoại (**foreign keys**) hoặc các cạnh (**edges**) trỏ lẫn nhau, transaction đảm bảo các tham chiếu luôn hợp lệ.
2. **Mô hình tài liệu (Document) có phi chuẩn hóa (Denormalization):** Khi thiếu `JOIN`, dữ liệu bị sao chép trùng lặp ở nhiều document; khi cập nhật phải sửa đồng bộ nhiều document cùng lúc.
3. **Cơ sở dữ liệu có Secondary Indexes:** Mỗi secondary index thực chất là một đối tượng dữ liệu riêng biệt. Thiếu transaction isolation, một bản ghi có thể đã xuất hiện ở index này nhưng chưa xuất hiện ở index khác.

---

## 4. Xử lý Lỗi và Abort (Handling Errors and Aborts)

Triết lý của **ACID database** là: *nếu có nguy cơ vi phạm Atomicity, Isolation hoặc Durability, thà hủy bỏ hoàn toàn transaction còn hơn để lại dữ liệu nửa vời*. Ngược lại, các hệ thống **leaderless replication** (như kiểu Dynamo, xem [[04 - Leaderless Replication (Dynamo-Style)]]) hoạt động theo triết lý **"best effort"**: làm được đến đâu hay đến đó, không tự hoàn tác, đẩy trách nhiệm sửa lỗi về phía ứng dụng.

Đáng tiếc là nhiều framework ORM phổ biến như **Rails ActiveRecord** hay **Django** mặc định không tự động retry transaction bị abort mà ném thẳng exception ra ngoài, làm mất dữ liệu người dùng nhập. Tuy nhiên, việc **retry** cũng không đơn giản và có **5 cạm bẫy cần lưu ý**:

1. **Commit thành công nhưng mất ACK mạng:** Server đã commit xong nhưng mạng đứt trước khi báo về cho client. Nếu client retry, transaction bị thực thi **2 lần** — trừ khi ứng dụng có cơ chế chống trùng lặp (*deduplication / idempotency*).
2. **Lỗi do quá tải (*Overload*):** Nếu transaction abort vì hệ thống quá tải, việc retry ngay lập tức sẽ đổ thêm dầu vào lửa. Cần giới hạn số lần retry, dùng **exponential backoff** và phân loại riêng lỗi quá tải.
3. **Lỗi tạm thời vs. Lỗi vĩnh viễn:** Chỉ nên retry với lỗi tạm thời (*deadlock*, *isolation violation*, đứt mạng thoáng qua, failover); retry sau lỗi vĩnh viễn (vi phạm ràng buộc `NOT NULL`, `UNIQUE`...) là vô ích.
4. **Tác dụng phụ bên ngoài database (*Side effects*):** Nếu transaction có gửi email hay gọi API bên thứ ba, các hành động này không tự rollback khi database abort và có thể bị gửi lặp khi retry (giải pháp đồng bộ nhiều hệ thống khác nhau là **Two-Phase Commit (2PC)** ở [[Ch09 - Consistency and Consensus]]).
5. **Client sập giữa lúc đang retry:** Dữ liệu mà client đang giữ để thử lại sẽ bị mất vĩnh viễn.

---

## 5. Liên kết & Ôn tập
- Tiếp theo: [[02 - Weak Isolation Levels (Read Committed and Snapshot Isolation)]]
- Quay lại Mục lục: [[Ch07 - Transactions]] | [[DDIA - Master Index]]
