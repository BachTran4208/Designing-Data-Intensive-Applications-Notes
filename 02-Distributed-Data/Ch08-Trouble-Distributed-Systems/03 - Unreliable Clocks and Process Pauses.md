---
tags:
  - ddia
  - distributed-systems
  - clocks
  - ntp
  - truetime
  - process-pauses
  - garbage-collection
part: "Part II - Distributed Data"
chapter: "Ch08"
status: complete
aliases:
  - Unreliable Clocks
  - Monotonic vs Time-of-Day Clocks
  - Process Pauses
  - Last Write Wins
  - TrueTime
related:
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[02 - Unreliable Networks]]"
  - "[[04 - Knowledge, Truth, and Lies (System Models and Safety-Liveness)]]"
  - "[[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 03 - Unreliable Clocks and Process Pauses

> [!important] Core Principle (Nguyên lý cốt lõi)
> Trong hệ thống phân tán, mỗi máy tính có bộ dao động thạch anh (*quartz crystal oscillator*) riêng với tốc độ chạy nhanh chậm khác nhau, và thông điệp gửi qua mạng mất thời gian bất định để tới nơi. Do đó, **không có một "thời gian toàn cục" (global clock) chính xác nào**. Dùng đồng hồ vật lý để sắp xếp thứ tự sự kiện (như *Last Write Wins*) có thể gây mất dữ liệu âm thầm, còn việc giả định một tiến trình chạy liên tục không bị ngắt quãng (*process pause*) có thể phá vỡ hoàn toàn tính an toàn của distributed lock/lease.

---

## 1. Hai Loại Đồng Hồ Trong Máy Tính: Time-of-Day vs. Monotonic

Ứng dụng thường dùng đồng hồ để trả lời hai nhóm câu hỏi: **đo khoảng thời gian (durations)** (ví dụ: request đã timeout chưa, p99 latency, QPS trong 5 phút qua, thời gian người dùng ở lại trang) và **xác định thời điểm (points in time)** (ví dụ: bài viết đăng lúc nào, khi nào gửi email nhắc nhở, khi nào cache hết hạn, timestamp trong log).

Máy tính hiện đại cung cấp ít nhất hai loại đồng hồ với mục đích hoàn toàn khác nhau:

| Đặc điểm | Time-of-Day Clock (Wall-clock time) | Monotonic Clock |
| :--- | :--- | :--- |
| **API tiêu biểu** | Linux: `clock_gettime(CLOCK_REALTIME)`<br>Java: `System.currentTimeMillis()` | Linux: `clock_gettime(CLOCK_MONOTONIC)`<br>Java: `System.nanoTime()` |
| **Ý nghĩa giá trị** | Số giây/mili-giây tính từ *epoch* (00:00:00 UTC ngày 01/01/1970, bỏ qua leap seconds). | Giá trị tuyệt đối **vô nghĩa** (có thể là số nano-giây từ lúc máy khởi động). Chỉ hiệu số giữa 2 lần đọc mới có nghĩa. |
| **Đồng bộ qua NTP** | Có đồng bộ với NTP server để khớp với các máy khác. | **Không** đồng bộ giờ tuyệt đối giữa các máy (không thể so sánh giá trị monotonic clock của 2 máy khác nhau). |
| **Tính đơn điệu (Tiến/Lùi)** | **Có thể nhảy giật lùi (jump back)** hoặc nhảy vọt tới nếu bị NTP ép reset khi lệch quá xa; có thể lặp lại/bỏ qua giây khi gặp *leap second*. | **Đảm bảo luôn tiến tới**, không bao giờ nhảy lùi. NTP chỉ có thể chỉnh nhẹ tần số chạy nhanh/chậm tối đa **±0.05%** (*slewing*). |
| **Công dụng đúng** | Gắn mốc thời gian sự kiện (nhưng cần cẩn trọng sai số). **Không dùng để đo duration/timeout!** | Đo **khoảng thời gian (elapsed time)** như timeout, latency trên cùng một máy. |

*Lưu ý kỹ thuật:* Trên máy chủ nhiều socket CPU, mỗi CPU có thể có bộ đếm riêng không đồng bộ hoàn toàn với CPU khác; hệ điều hành cố gắng bù trừ để giữ tính đơn điệu cho thread khi nhảy CPU, nhưng vẫn nên giữ sự thận trọng. Ngoài ra, trên các hệ thống Windows cũ, time-of-day clock từng có độ phân giải thô tới **10 ms**.

---

## 2. Đồng Bộ Đồng Hồ (NTP) và 7 Nguồn Sai Số Thực Tế

Giao thức **NTP (Network Time Protocol)** điều chỉnh đồng hồ máy tính theo nhóm server nối với nguồn chuẩn (như bộ thu **GPS** hoặc đồng hồ nguyên tử). Tuy nhiên, đồng hồ phần cứng và NTP kém tin cậy hơn nhiều so với kỳ vọng:
1. **Trôi đồng hồ (Clock drift):** Thạch anh chạy nhanh/chậm tùy theo **nhiệt độ máy**. Google giả định mức trôi **200 ppm** (*parts per million*) cho server của họ — tương đương trôi **6 ms** nếu đồng bộ mỗi 30 giây, hoặc **17 giây** nếu đồng bộ mỗi ngày một lần.
2. **Nhảy thời gian do ép reset:** Nếu đồng hồ cục bộ lệch quá xa NTP server, nó có thể từ chối đồng bộ hoặc bị **ép đặt lại (forcibly reset)**, khiến ứng dụng thấy thời gian nhảy ngược về quá khứ.
3. **Firewall chặn NTP âm thầm:** Nếu một node bị tường lửa chặn cổng NTP do cấu hình nhầm, lỗi này có thể không ai phát hiện trong thời gian dài.
4. **Giới hạn bởi độ trễ mạng:** Độ chính xác của NTP không thể vượt qua độ biến thiên trễ mạng. Thực nghiệm cho thấy đồng bộ qua internet đạt sai số tối thiểu khoảng **35 ms**, và có thể vọt lên **khoảng 1 giây** khi mạng nghẽn (hoặc client NTP bỏ cuộc hẳn).
5. **NTP server cấu hình sai:** Có những NTP server báo sai lệch tới **hàng giờ**. Client NTP thường hỏi nhiều server và loại bỏ giá trị ngoại lai (*outliers*), nhưng đặt tính đúng đắn hệ thống vào giờ của một "người lạ trên internet" vẫn đầy rủi ro.
6. **Giây nhuận (Leap seconds):** Làm một phút có **59 hoặc 61 giây**, từng đánh sập hàng loạt hệ thống lớn (như sự cố Cloudflare DNS, Linux/Java năm 2012). Giải pháp tốt nhất là để NTP server "nói dối" bằng cách rải đều 1 giây đó ra cả ngày (**smearing**).
7. **Ảo hóa & Thiết bị người dùng:** Trên VM, đồng hồ bị ảo hóa; khi CPU bị nhường cho VM khác hàng chục mili-giây, ứng dụng trong VM thấy đồng hồ đột ngột nhảy vọt. Trên thiết bị người dùng (điện thoại, laptop), người dùng thậm chí có thể tự chỉnh sai ngày giờ để gian lận game.

*Ngoại lệ đầu tư lớn:* Quy định **MiFID II** ở châu Âu yêu cầu các quỹ giao dịch tần suất cao (*high-frequency trading*) đồng bộ đồng hồ trong phạm vi **100 microseconds** so với UTC (dùng bộ thu GPS, giao thức **PTP — Precision Time Protocol** và giám sát gắt gao). Điều này khả thi nhưng cực kỳ tốn kém và phức tạp.

---

## 3. Hệ Lụy Khi Tin Vào Đồng Hồ Đồng Bộ

> [!warning] Lỗi đồng hồ gây mất dữ liệu âm thầm (Silent Data Loss)
> Nếu CPU hỏng hay mạng đứt, hệ thống thường báo lỗi rõ ràng và được sửa ngay. Nhưng nếu đồng hồ thạch anh bị lỗi hoặc NTP bị chặn, mọi thứ trông vẫn chạy bình thường trong khi đồng hồ trôi dần — dẫn đến **mất dữ liệu âm thầm và tinh vi** thay vì crash ầm ĩ. Nếu phần mềm buộc phải dùng đồng hồ đồng bộ, bạn **phải giám sát (monitor) độ lệch đồng hồ (clock offset)** giữa các máy và loại bỏ ngay node nào lệch quá ngưỡng.

### 3.1 Dùng Timestamp để sắp xếp sự kiện: Cái bẫy của Last Write Wins (LWW)

Một ứng dụng rất hay cám dỗ lập trình viên dùng *time-of-day clock* là phân xử thứ tự ghi trong hệ thống đa node (chiến lược **Last Write Wins — LWW**, dùng trong **Cassandra** và **Riak**). Figure 8-3 minh họa thảm họa của LWW ngay cả khi độ lệch đồng hồ cực nhỏ (< 3 ms):

![[fig-8-03.png]]
*Figure 8-3: Lệnh ghi của Client B xảy ra sau về mặt nhân quả so với lệnh ghi của Client A, nhưng lại mang timestamp sớm hơn.*

**Guided Walkthrough theo Figure 8-3:**
- Trên hình có 5 dòng thời gian: **Client A**, **Node 1**, **Node 2**, **Node 3**, và **Client B**. Đồng hồ của `Node 3` chạy chậm hơn `Node 1` chỉ khoảng 3 ms (ví dụ khi `Node 1` ở `42.004`, `Node 3` mới ở `42.001`–`42.002`).
- **Bước 1:** `Client A` gửi lệnh `set x = 1` tới `Node 1`. `Node 1` ghi nhận tại thời điểm `42.004` trên đồng hồ của mình, trả `ok` cho `Client A`, và bắt đầu sao chép thông điệp `x=1, ts=42.004` tới `Node 2` và `Node 3`.
- **Bước 2:** Thông điệp từ `Node 1` tới `Node 3` (khi đồng hồ `Node 3` đang giữa `42.002` và `42.003`). Ngay sau đó, `Client B` đọc được `x=1` và gửi lệnh `increment x += 1` tới `Node 3`. `Node 3` xử lý lệnh này khi đồng hồ của nó là `42.003`, trả `ok` cho `Client B`, và sao chép `x=2, ts=42.003` tới `Node 1` (tới nơi lúc `42.007`) và `Node 2`.
- **Bước 3:** `Node 2` nhận cả hai thông điệp: `x=1 (ts=42.004)` và `x=2 (ts=42.003)`. Dù `x=2` chắc chắn xảy ra **sau về mặt nhân quả** (*causally later*), `Node 2` so sánh timestamp thấy `42.004 > 42.003`, nên kết luận `x=1` mới hơn và **vứt bỏ lệnh ghi `x=2`**! Phép tăng của `Client B` biến mất không dấu vết.

**3 vấn đề căn bản của LWW (dù tạo timestamp ở client hay server):**
1. **Dữ liệu biến mất bí ẩn:** Một node có đồng hồ chạy chậm không thể ghi đè lên dữ liệu do node chạy nhanh ghi trước đó cho đến khi hết khoảng lệch thời gian.
2. **Vi phạm nhân quả:** LWW không phân biệt được hai lệnh ghi xảy ra tuần tự nối tiếp nhau với hai lệnh ghi đồng thời thực sự (cần **Logical clocks** như *Version Vectors* — xem [[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]).
3. **Trùng timestamp:** Hai node có thể sinh ra cùng một timestamp (nhất là ở độ phân giải ms), buộc phải dùng *tiebreaker* (như số ngẫu nhiên lớn), tiếp tục gây vi phạm nhân quả.

*Tại sao NTP không thể giải quyết triệt để?* Để sắp xếp đúng thứ tự gửi-nhận gói tin, độ chính xác của đồng hồ phải tốt hơn đáng kể so với thứ nó đang đo (tức độ trễ mạng) — điều bất khả thi khi bản thân độ chính xác của NTP lại bị giới hạn bởi chính *network round-trip time*! Thay vào đó, **Logical clocks** (dựa trên bộ đếm tăng dần phản ánh quan hệ nhân quả thay vì thời gian vật lý) mới là công cụ an toàn.

### 3.2 Khoảng Bất Định (Confidence Interval) & Google Spanner TrueTime

Dù `clock_gettime()` trả về độ phân giải micro-giây hay nano-giây, những chữ số cuối đó hoàn toàn vô nghĩa nếu sai số thực tế là **±100 ms**. Một lần đọc đồng hồ thực chất là một **khoảng tin cậy (confidence interval)** (ví dụ chắc chắn 95% thời gian thực nằm trong `[10.3s, 10.5s]`), nhưng hầu hết hệ điều hành đều giấu nhẹm độ bất định này.

**Ngoại lệ nổi tiếng — Google Spanner & TrueTime API:**
- Khi hỏi thời gian hiện tại, **TrueTime** trả về một cặp `[earliest, latest]` đảm bảo thời gian thực chắc chắn nằm trong khoảng đó (độ rộng khoảng phụ thuộc vào thời gian từ lần đồng bộ gần nhất với đồng hồ chuẩn).
- Để triển khai **Snapshot Isolation toàn cục** qua nhiều datacenter mà không cần nút cổ chai điều phối transaction ID toàn cục (lưu ý: các bộ sinh ID phân tán như *Twitter Snowflake* không đảm bảo thứ tự nhân quả ở quy mô mili-giây), Spanner sử dụng nguyên lý: nếu hai khoảng tin cậy $A = [A_{\text{earliest}}, A_{\text{latest}}]$ và $B = [B_{\text{earliest}}, B_{\text{latest}}]$ **không giao nhau** ($A_{\text{latest}} < B_{\text{earliest}}$), thì $B$ chắc chắn xảy ra sau $A$.
- Để đảm bảo điều này, trước khi commit một giao dịch read-write, Spanner **chủ động chờ (sleep) hết đúng độ dài của khoảng tin cậy** (*commit wait*). Để thời gian chờ ngắn nhất có thể, Google trang bị **bộ thu GPS hoặc đồng hồ nguyên tử** trong mỗi datacenter, giữ sai số đồng hồ ở mức khoảng **7 ms**.

---

## 4. Tạm Dừng Tiến Trình (Process Pauses)

Hãy xem đoạn code giả định một Leader giữ **lease** (khóa có thời hạn) để biết mình vẫn còn quyền nhận lệnh ghi:

```java
while (true) {
    request = getIncomingRequest();
    // Đảm bảo lease còn ít nhất 10 giây
    if (lease.expiryTimeMillis - System.currentTimeMillis() < 10000) {
        lease = lease.renew();
    }
    if (lease.isValid()) {
        process(request);
    }
}
```

Đoạn code này mắc **hai lỗi chết người**:
1. So sánh `expiryTimeMillis` (do máy khác tính) với `System.currentTimeMillis()` (đồng hồ cục bộ) — sẽ sai lệch nếu hai máy lệch giờ.
2. Ngay cả khi đổi sang *monotonic clock*, nó vẫn giả định khoảng thời gian giữa `lease.isValid()` và `process(request)` là rất nhỏ (< 10 giây). Nhưng nếu tiến trình bị **tạm dừng 15 giây** ngay tại dòng `lease.isValid()` thì sao? Khi tỉnh dậy, lease đã hết hạn và node khác đã lên làm Leader, nhưng thread này không hề hay biết và vẫn thực thi `process(request)`!

**7 nguyên nhân thực tế khiến một tiến trình bị tạm dừng bất ngờ ở bất kỳ dòng code nào:**
1. **Stop-the-world Garbage Collection (GC):** Các runtime như JVM đôi khi phải dừng toàn bộ thread ứng dụng để dọn rác — những lần GC pause kéo dài **vài phút** đã được ghi nhận trong thực tế (ngay cả các bộ GC "concurrent" như HotSpot CMS vẫn có những pha phải *stop-the-world*).
2. **Tạm dừng Máy ảo (VM Suspend / Live Migration):** Hypervisor có thể đóng băng toàn bộ VM (lưu RAM ra đĩa) để di chuyển VM sang host vật lý khác mà không cần reboot.
3. **Thiết bị người dùng ngủ:** Người dùng gập nắp laptop làm tiến trình dừng tùy ý và chạy tiếp khi mở máy.
4. **OS Context Switch & Hypervisor Steal Time:** CPU bận quá tải khiến thread nằm chờ trong *run queue* rất lâu, hoặc VM bị mất CPU vào tay VM khác (*steal time*).
5. **Synchronous Disk I/O:** Đọc/ghi đĩa đồng bộ chậm — thậm chí xảy ra ngầm mà code không hề nhắc tới file (ví dụ *Java classloader* nạp lười file `.class` khi mới dùng lần đầu, hay đĩa thực chất là ổ đĩa mạng như **Amazon EBS** chịu thêm độ trễ mạng).
6. **Paging / Swapping & Thrashing:** Nếu OS bật *swap* lên đĩa, một thao tác truy cập RAM bình thường có thể gây *page fault* bắt thread chờ đọc đĩa; khi thiếu RAM trầm trọng sẽ rơi vào **thrashing** (máy chỉ lo tráo trang nhớ qua lại mà không làm được việc gì). Do đó, server database thường **tắt swap** (thà để OOM killer giết process còn hơn để nó lê lết).
7. **Tín hiệu `SIGSTOP` / `SIGCONT`:** Nhấn `Ctrl-Z` trong shell hoặc admin gửi nhầm tín hiệu `SIGSTOP` sẽ đóng băng tiến trình lập tức cho tới khi nhận `SIGCONT`.

> [!note] So sánh với lập trình đa luồng trên 1 máy
> Trên một máy, ta có *mutex, semaphore, atomic counter, lock-free data structures* để chống race condition do context switch. Nhưng trong hệ thống phân tán, **không có bộ nhớ dùng chung** — chỉ có thông điệp qua mạng không tin cậy. Một node phải luôn giả định mình có thể bị "đóng băng" bất cứ lúc nào trong khi phần còn lại của thế giới vẫn tiếp tục chạy và thậm chí đã tuyên bố nó chết.

### 4.1 Đảm bảo thời gian phản hồi (Hard Real-Time) & Giảm tác động GC
- **Hard Real-Time Systems:** Hệ thống điều khiển máy bay, tên lửa, túi khí ô tô bắt buộc phải phản hồi trước một *deadline* cứng; nếu trễ dù chỉ một chút do GC pause sẽ gây tai nạn thảm khốc. Chúng đòi hỏi **RTOS (Real-Time Operating System)**, cấm/hạn chế cấp phát bộ nhớ động, kiểm thử *worst-case execution time* ở mọi tầng phần mềm. Lưu ý: *"Real-time" không đồng nghĩa với "high-performance"* (thực tế thông lượng có thể thấp hơn vì phải ưu tiên tính kịp thời), và hoàn toàn khác với nghĩa "real-time trên web" (push data / stream processing). Với hệ thống dữ liệu server-side thông thường, chi phí làm hard real-time là quá đắt và không phù hợp.
- **Mẹo giảm tác động GC không cần RTOS:**
  - *Coi GC pause như planned outage:* Nếu runtime báo trước sắp phải full GC, ứng dụng ngừng nhận request mới vào node đó, xử lý nốt request đang dở, thực hiện GC trong im lặng rồi mới mở lại traffic (một số hệ thống giao dịch tài chính độ trễ thấp dùng cách này để làm mượt p99 latency).
  - *Rolling restart định kỳ:* Chỉ dùng GC cho *short-lived objects* (thu gom rất nhanh) và chủ động chuyển traffic rồi restart từng node trước khi *long-lived objects* tích tụ đủ để kích hoạt full GC.

---

## 5. Liên kết mở rộng
- Tiếp theo: [[04 - Knowledge, Truth, and Lies (System Models and Safety-Liveness)]] — Khi node bị cô lập hoặc ngủ quên, ai định nghĩa "sự thật" và làm sao ngăn node "xác sống" phá hoại dữ liệu?
- Tổng quan chương: [[Ch08 - The Trouble with Distributed Systems]]
