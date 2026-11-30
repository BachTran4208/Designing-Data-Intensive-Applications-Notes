---
tags:
  - ddia
  - replication
  - leaderless
  - dynamo
  - quorum
  - hinted-handoff
part: "Part II - Distributed Data"
chapter: "Ch05"
status: complete
aliases:
  - Leaderless Replication
  - Dynamo-Style
  - Quorum Consistency
  - Sloppy Quorum
  - Hinted Handoff
related:
  - "[[Ch05 - Replication]]"
  - "[[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]"
  - "[[Ch06 - Partitioning]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 04 - Leaderless Replication (Dynamo-Style)

> [!important] Core Principle (Nguyên lý cốt lõi)
> Khác với single-leader và multi-leader (nơi Leader quyết định thứ tự ghi), **Leaderless Replication** loại bỏ hoàn toàn khái niệm Leader: **bất kỳ replica nào cũng có thể nhận trực tiếp lệnh ghi từ client**. Được Amazon hồi sinh qua hệ thống **Dynamo** (cùng các hậu duệ mã nguồn mở như **Riak, Cassandra, Voldemort**), kiến trúc này đạt độ sẵn sàng cực cao nhờ cơ chế **Quorum reads/writes ($w + r > n$)**, **Read repair**, **Anti-entropy**, và **Sloppy quorums** — nhưng phải đánh đổi bằng việc không đảm bảo thứ tự ghi và nhiều tình huống biên trả về dữ liệu cũ.

---

## 1. Bối cảnh & Ghi dữ liệu khi có Node sập (Không có Failover)

Trong kiến trúc leaderless, client gửi thẳng lệnh ghi song song tới nhiều replicas (hoặc thông qua một *coordinator node* làm thay, nhưng coordinator **không áp đặt thứ tự ghi** như Leader). Do đó, khái niệm **failover hoàn toàn không tồn tại**.

Hãy theo dõi kịch bản ghi khi một trong ba replica đang sập, rồi sau đó phục hồi bằng *Read repair* trong Figure 5-10:

![[fig-5-10.png]]
*Figure 5-10: Ghi quorum, đọc quorum và sửa chữa khi đọc (read repair) sau một sự cố sập node.*

**Giải thích từng bước theo Figure 5-10:**
1. **Ghi khi `Replica 3` sập (`node offline`):** **User 1234** gửi lệnh ghi `set key = users.1234.picture_url, value = 'me-new.jpg'` song song tới cả 3 replicas. **`Replica 1`** và **`Replica 2`** nhận ghi và trả về `ok`, còn **`Replica 3`** đang offline nên bỏ lỡ lệnh ghi này (dấu gạch chéo `X`). Vì cấu hình chỉ cần 2 trên 3 replicas xác nhận là đủ (`w = 2`), client coi lệnh ghi này đã thành công và phớt lờ sự vắng mặt của `Replica 3`.
2. **Đọc song song & Phát hiện bản sao cũ:** Khi `Replica 3` online trở lại, nó vẫn chỉ giữ dữ liệu cũ (`version = 6`). Khi **User 2345** thực hiện `get key = users.1234.picture_url`, client gửi yêu cầu đọc song song tới cả 3 replicas và nhận về các phản hồi khác nhau: `Replica 1` và `Replica 2` trả về `value = 'me-new.jpg', version = 7`, trong khi `Replica 3` trả về `value = 'me-old.jpg', version = 6`.
3. **Read repair:** Dựa vào số phiên bản (`version = 7 > 6`), client biết `Replica 3` bị cũ và tự động gửi ngược lệnh `set value = 'me-new.jpg', version = 7` xuống **`Replica 3`** để vá lại dữ liệu (nhận `ok`).

### Hai cơ chế đồng bộ bù cho Node từng sập
- **Read Repair:** Client sửa chữa ngay các bản sao cũ khi phát hiện trong lúc đọc song song (như Figure 5-10). Rất hiệu quả cho dữ liệu được đọc thường xuyên.
- **Anti-Entropy Process:** Một tiến trình chạy ngầm liên tục quét tìm sự khác biệt dữ liệu giữa các replicas và copy dữ liệu thiếu từ node này sang node kia (không theo thứ tự ghi và có thể có độ trễ lớn). *(Cảnh báo: **Voldemort** không có tiến trình anti-entropy — nếu chỉ dựa vào read repair thì dữ liệu ít được đọc có thể bị thiếu trên một số replica và giảm độ bền vững).*

---

## 2. Quorums cho Đọc và Ghi ($w + r > n$)

Tổng quát hóa ví dụ trên: giả sử có **$n$** replicas, mỗi lệnh ghi phải được ít nhất **$w$** node xác nhận mới coi là thành công, và mỗi lệnh đọc phải truy vấn ít nhất **$r$** node. **Miễn là $w + r > n$**, ta kỳ vọng mọi lệnh đọc sẽ lấy được dữ liệu mới nhất vì **tập hợp $w$ node đã ghi và tập hợp $r$ node được đọc chắc chắn phải giao nhau tại ít nhất 1 node**.

Thông thường $n$ là số lẻ (3 hoặc 5) và $w = r = (n + 1) / 2$ (làm tròn lên — gọi là *majority quorum*). Khi $w < n$ và $r < n$, hệ thống vẫn hoạt động bình thường khi có node sập: ví dụ với $n = 3, w = 2, r = 2$ chịu được 1 node sập; với $n = 5, w = 3, r = 3$ chịu được **2 node sập** như minh họa ở Figure 5-11:

![[fig-5-11.png]]
*Figure 5-11: Nếu $w + r > n$, ít nhất một trong số $r$ replicas mà bạn đọc chắc chắn đã nhìn thấy lệnh ghi thành công gần nhất.*

**Giải thích theo Figure 5-11:**
- Với `n = 5 replicas`, client `write` gửi song song tới cả 5 node; dù `Replica 4` và `Replica 5` bị lỗi (`X`), lệnh ghi vẫn thành công vì đã đủ **`w = 3 successful writes`** (`Replica 1, 2, 3`).
- Ở chiều ngược lại, client `read` gửi song song tới cả 5 node; dù `Replica 1` và `Replica 2` không phản hồi (`X`), lệnh đọc vẫn thành công vì đã nhận đủ **`r = 3 successful reads`** (`Replica 3, 4, 5`). Nhìn vào hai khung nét đứt giao nhau, **`Replica 3`** nằm ở phần giao — đảm bảo mang giá trị mới nhất tới cho client đọc!
- Nếu đặt $w$ và $r$ nhỏ sao cho $w + r \le n$, khả năng đọc phải dữ liệu cũ tăng lên, nhưng đổi lại độ trễ thấp hơn và độ sẵn sàng (availability) cao hơn khi đứt mạng diện rộng.

---

## 3. Giới hạn của Quorum Consistency & Giám sát độ trễ (Monitoring Staleness)

> [!warning] Ngay cả khi $w + r > n$, bạn VẪN có thể đọc phải dữ liệu cũ!
> Trong thực tế, không nên xem công thức $w + r > n$ là một cam kết tuyệt đối (*absolute guarantee*), bởi rất nhiều tình huống biên có thể phá vỡ nó:
> 1. **Sloppy Quorum:** Các lệnh ghi $w$ rơi vào những node khác với tập $r$ node đọc nên không còn điểm giao.
> 2. **Ghi đồng thời (Concurrent Writes):** Hai lệnh ghi xảy ra cùng lúc không rõ thứ tự; nếu dùng *Last Write Wins (LWW)* dựa trên đồng hồ, dữ liệu có thể bị mất do lệch đồng hồ (*clock skew*).
> 3. **Ghi đồng thời với Đọc:** Lệnh ghi mới chỉ kịp tới một phần các replica; kết quả đọc lúc đó là bất định (lúc ra cũ, lúc ra mới).
> 4. **Ghi thất bại không bị Rollback:** Nếu lệnh ghi thành công trên 1 replica nhưng thất bại trên các replica khác (do đầy đĩa) khiến tổng số ít hơn $w$, hệ thống báo lỗi cho client nhưng **không rollback** trên replica đã ghi $\rightarrow$ các lần đọc sau vẫn có thể đọc nhầm giá trị từ lệnh ghi "đã thất bại" đó.
> 5. **Phục hồi Node từ bản sao cũ:** Nếu một node chứa giá trị mới bị sập và được khôi phục bằng cách copy từ một replica cũ, số lượng replica giữ giá trị mới bị tụt xuống dưới $w$, phá vỡ điều kiện quorum.
> 6. **Timing Edge Cases:** Ngay cả khi mọi thứ chạy bình thường, vẫn có những tình huống bất lợi về thời gian làm vi phạm tính tuyến tính (*Linearizability*, [[Ch09 - Consistency and Consensus]]).

Vì những lý do trên, hệ thống Dynamo-style thường **không cung cấp sẵn** *read-your-writes*, *monotonic reads*, hay *consistent prefix reads* ([[02 - Problems with Replication Lag]]). Ngoài ra, về mặt vận hành (**Monitoring staleness**), trong khi single-leader dễ dàng đo *replication lag* bằng cách trừ vị trí log của Follower cho Leader, thì **leaderless replication không có thứ tự ghi cố định** nên việc đo lường độ cũ dữ liệu rất khó khăn (nếu không có anti-entropy, một bản ghi ít đọc có thể cũ hàng năm trời).

---

## 4. Sloppy Quorums, Hinted Handoff & Đa Datacenter

Khi mạng bị chia cắt, một client có thể bị cô lập khỏi các node giữ dữ liệu gốc của nó dù các node khác trong cụm lớn vẫn kết nối được. Lúc này ta đứng trước lựa chọn: hoặc trả về lỗi vì không đủ quorum $w$, hoặc **tạm thời chấp nhận ghi lên các node còn liên lạc được dù chúng không nằm trong $n$ "home nodes" của dữ liệu** — đây chính là **Sloppy Quorum** (ví như bạn bị khóa ngoài cửa nhà nên tạm sang ngủ nhờ trên ghế sofa nhà hàng xóm).

Khi sự cố mạng được khắc phục, các node giữ tạm dữ liệu đó sẽ gửi trả dữ liệu về đúng các "home nodes" ban đầu — cơ chế này gọi là **Hinted Handoff**.
- **Đánh đổi:** Sloppy quorum tăng mạnh *write availability* (miễn có bất kỳ $w$ node nào sống là ghi được), nhưng **nó không phải quorum thực sự** mà chỉ là một cam kết về *durability* (dữ liệu đã được cất ở $w$ nơi nào đó). Ngay cả khi $w + r > n$, bạn vẫn **không chắc đọc được giá trị mới nhất** cho đến khi quá trình hinted handoff hoàn tất. *(Mặc định bật trong **Riak**, mặc định tắt trong **Cassandra** và **Voldemort**).*

**Vận hành đa Datacenter:**
- **Cassandra** và **Voldemort** tính tổng số bản sao $n$ trải dài trên tất cả các datacenter; client gửi ghi tới mọi bản sao nhưng thường chỉ chờ xác nhận quorum từ các node **trong datacenter cục bộ** để tránh độ trễ xuyên lục địa (các datacenter khác nhận bất đồng bộ).
- **Riak** giữ toàn bộ giao tiếp client–node và $n$ bản sao nằm gọn trong **một datacenter**, còn sao chép giữa các datacenter chạy ngầm bất đồng bộ giống mô hình multi-leader.
