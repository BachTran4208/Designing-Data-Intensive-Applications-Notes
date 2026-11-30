---
tags:
  - ddia
  - distributed-systems
  - network-faults
  - timeouts
  - queueing
  - tcp-udp
part: "Part II - Distributed Data"
chapter: "Ch08"
status: complete
aliases:
  - Unreliable Networks
  - Network Partitions
  - Timeouts and Unbounded Delays
  - Synchronous vs Asynchronous Networks
related:
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[01 - Faults and Partial Failures]]"
  - "[[03 - Unreliable Clocks and Process Pauses]]"
  - "[[04 - Knowledge, Truth, and Lies (System Models and Safety-Liveness)]]"
  - "[[01 - Leaders and Followers (Single-Leader Replication)]]"
---

# 02 - Unreliable Networks

> [!important] Core Principle (Nguyên lý cốt lõi)
> Các hệ thống phân tán hiện đại hầu hết là hệ thống **shared-nothing** giao tiếp qua **mạng gói tin bất đồng bộ (asynchronous packet networks)** như Ethernet và IP. Loại mạng này không có bất kỳ đảm bảo nào về việc gói tin có đến nơi hay không và mất bao lâu để đến. Khi gửi một yêu cầu mà không nhận được phản hồi, **bạn hoàn toàn không thể phân biệt được** lỗi do mạng hay lỗi do node đích.

---

## 1. Mạng Bất Đồng Bộ & Sự Mập Mờ Khi Mất Phản Hồi

Trong kiến trúc **shared-nothing**, mỗi máy có RAM và đĩa cứng riêng, chỉ có thể giao tiếp với nhau bằng cách gửi thông điệp qua mạng. Khi bạn gửi một request tới một service và chờ response, có ít nhất **6 điều** có thể xảy ra khiến bạn không thấy phản hồi:
1. **Request bị mất** trên đường đi (ví dụ ai đó rút nhầm dây mạng).
2. **Request đang nằm chờ trong hàng đợi** và sẽ được giao muộn hơn (do mạng hoặc node nhận quá tải).
3. **Node đích đã sập** (crash hoặc mất điện).
4. **Node đích tạm thời ngừng phản hồi** (ví dụ đang kẹt *stop-the-world GC pause* — xem [[03 - Unreliable Clocks and Process Pauses]]), nhưng lát nữa sẽ hồi phục và chạy tiếp.
5. **Node đích đã xử lý xong request**, nhưng **response bị mất** trên đường quay về (ví dụ switch cấu hình sai).
6. **Node đích đã xử lý xong request**, nhưng **response bị trễ** và sẽ đến muộn hơn (do mạng hoặc chính máy gửi đang quá tải).

![[fig-8-01.png]]
*Figure 8-1: Khi bạn gửi một request mà không nhận được phản hồi, không thể phân biệt được (a) request bị mất, (b) node đích bị sập, hay (c) response bị mất.*

**Guided Walkthrough theo Figure 8-1:**
- Hình vẽ biểu diễn 3 dòng thời gian song song từ trái sang phải (`time`): **Client** (trên cùng), **Network** (ở giữa), và **Service** (dưới cùng).
- **Trường hợp (a):** `Client` gửi mũi tên request xuống, nhưng mũi tên bị gạch chéo (`✕`) ngay tại đường `Network`. `Client` chờ mãi và chỉ thấy dấu hỏi chấm (`???`) — không biết chuyện gì xảy ra.
- **Trường hợp (b):** Request đi xuyên qua `Network` tới gần `Service`, nhưng bị chặn (`✕`) vì `Service` đang ở trạng thái hộp xám `node unresponsive`. `Client` tiếp tục thấy `???`.
- **Trường hợp (c):** Request đi trọn vẹn qua `Network` và chạm tới `Service`. `Service` xử lý xong, gửi mũi tên phản hồi `ok` quay ngược lên, nhưng phản hồi bị gạch chéo (`✕`) ngay tại `Network`. `Client` vẫn chỉ nhận được sự im lặng (`???`) giống hệt (a) và (b).

Cách xử lý thông thường là đặt **timeout**: quá hạn mà không thấy hồi âm thì coi như thất bại. Tuy nhiên, khi timeout xảy ra, bạn **vẫn không biết node kia đã nhận được request hay chưa** (nếu request vẫn đang kẹt trong hàng đợi ở đâu đó, nó vẫn có thể được giao và thực thi sau khi bạn đã bỏ cuộc).

---

## 2. Lỗi Mạng Trong Thực Tế & Tầm Quan Trọng Của Việc Kiểm Thử

Ngay cả trong môi trường datacenter được một công ty kiểm soát chặt chẽ, lỗi mạng vẫn xảy ra thường xuyên đáng ngạc nhiên:
- Một nghiên cứu tại một datacenter cỡ trung bình ghi nhận khoảng **12 sự cố mạng mỗi tháng**: một nửa làm mất kết nối từng máy đơn lẻ, một nửa làm mất kết nối **cả một rack**.
- Nghiên cứu khác đo tỷ lệ lỗi của *top-of-rack switches*, *aggregation switches* và *load balancers* chỉ ra rằng: **mua thêm thiết bị mạng dự phòng không giảm lỗi nhiều như kỳ vọng**, vì nó không chống lại được **lỗi con người** (cấu hình sai switch) — nguyên nhân hàng đầu gây sập hệ thống.
- Dịch vụ cloud công cộng như **Amazon EC2** nổi tiếng với các lỗi mạng chập chờn (*transient network glitches*). Ngay cả datacenter riêng cũng không miễn nhiễm: một lỗi khi nâng cấp phần mềm switch có thể kích hoạt tái cấu hình topo mạng, làm gói tin bị trễ **hơn 1 phút**. Cá mập có thể cắn đứt cáp quang biển. Thậm chí có lỗi card mạng (NIC) chỉ nhận được gói tin đến (*inbound*) mà **làm rơi toàn bộ gói tin đi (*outbound*)** — tức đường truyền một chiều vẫn chạy không đảm bảo chiều ngược lại hoạt động.

> [!note] Thuật ngữ: Network Partition vs. Network Fault
> Khi một phần mạng bị cô lập khỏi phần còn lại do sự cố mạng, người ta thường gọi là **network partition** (hay *netsplit*). Trong sách DDIA, tác giả hay dùng từ chung **network fault** để tránh nhầm lẫn với khái niệm *partition (shard)* trong lưu trữ ở [[Ch06 - Partitioning]].

**Tại sao không thể bỏ qua lỗi mạng?** Nếu phần mềm không định nghĩa và kiểm thử cách xử lý lỗi mạng, hậu quả có thể cực kỳ thảm khốc: cụm server bị **deadlock vĩnh viễn** không phục vụ được nữa ngay cả khi mạng đã khôi phục, hoặc **xóa sạch toàn bộ dữ liệu**. Xử lý lỗi mạng không nhất thiết phải "chịu lỗi hoàn hảo" — với mạng ổn định, đơn giản hiển thị thông báo lỗi cho người dùng trong lúc mạng trục trặc cũng là lựa chọn hợp lệ — nhưng bạn **bắt buộc phải biết** phần mềm phản ứng thế nào và đảm bảo nó tự hồi phục được sau sự cố (đây là lý do ra đời các công cụ như *Chaos Monkey*).

---

## 3. Phát Hiện Lỗi (Detecting Faults)

Nhiều hệ thống cần tự động phát hiện node chết (ví dụ: load balancer ngừng đẩy traffic vào node chết, hoặc single-leader database thực hiện failover đôn follower lên làm leader). Đôi khi tầng dưới có thể trả về tín hiệu nhanh:
- **TCP RST / FIN:** Nếu máy đích vẫn bật nhưng không có tiến trình nào lắng nghe ở cổng đích (do process đã crash), OS sẽ gửi gói `RST` hoặc `FIN` để đóng/từ chối kết nối. *Hạn chế:* Nếu process crash đúng lúc đang xử lý request, bạn không biết nó đã xử lý được bao nhiêu dữ liệu.
- **Script thông báo từ OS:** Nếu process sập (hoặc bị admin kill) nhưng OS vẫn sống, một script có thể báo cho các node khác biết để tiếp quản ngay mà không cần đợi timeout (ví dụ **Apache HBase** dùng cách này).
- **Quản trị Switch / ICMP:** Có thể query giao diện quản trị của switch trong datacenter để phát hiện đứt link vật lý, hoặc nhận gói `ICMP Destination Unreachable` từ router. *Hạn chế:* Không dùng được qua internet hoặc cloud dùng chung, và bản thân router cũng chịu giới hạn như các node khác.

**Kết luận quan trọng:** Dù **TCP** xác nhận gói tin đã tới máy đích, ứng dụng trên máy đó có thể đã crash trước khi kịp đọc gói tin. Để chắc chắn một request thành công, bạn **bắt buộc phải nhận được phản hồi tích cực từ chính ứng dụng đích** (*positive response from the application itself*). Nếu không, bạn chỉ có thể retry và chờ **timeout** rồi tuyên bố node đó đã chết.

---

## 4. Timeouts và Độ Trễ Không Giới Hạn (Unbounded Delays)

Đặt timeout bao lâu là câu hỏi không có đáp án đơn giản:
- **Timeout quá dài:** Phải chờ lâu mới phát hiện node chết (người dùng chờ mỏi mòn hoặc thấy lỗi).
- **Timeout quá ngắn:** Phát hiện nhanh nhưng rủi ro **kết luận nhầm (premature timeout)** một node đang sống thành đã chết chỉ vì nó hơi chậm tạm thời (do tăng tải hoặc nghẽn mạng). Hệ quả cực kỳ nguy hiểm:
  1. **Thực thi trùng lặp:** Node cũ thực chất vẫn sống và đang làm dở việc (ví dụ gửi email), node mới lại tiếp quản và làm lại lần nữa.
  2. **Cascading failure (Lỗi dây chuyền):** Khi một node bị coi là chết, tải của nó được dồn sang các node khác. Nếu hệ thống vốn đang quá tải, việc dồn tải này làm các node còn lại chậm theo và tiếp tục bị coi là chết — trong trường hợp tệ nhất, **tất cả các node đều tuyên bố nhau đã chết và toàn hệ thống tê liệt**.

Trong một hệ thống giả tưởng có **bounded delay** (mạng đảm bảo giao hoặc mất gói tối đa trong thời gian $d$, server đảm bảo xử lý tối đa trong thời gian $r$), ta có thể đặt timeout chính xác là $2d + r$. Nhưng mạng bất đồng bộ thực tế có **unbounded delays** (không có trần thời gian tối đa).

### 4.1 Nguyên nhân gây biến thiên độ trễ: Network Congestion và Queueing

Giống như kẹt xe trên đường bộ, sự biến thiên độ trễ trên mạng chủ yếu đến từ **xếp hàng (queueing)**:

![[fig-8-02.png]]
*Figure 8-2: Nếu nhiều máy cùng gửi lưu lượng mạng tới cùng một đích, hàng đợi tại switch có thể bị đầy. Ở đây, Port 1, 2 và 4 đều đang cố gửi gói tin tới Port 3.*

**Guided Walkthrough theo Figure 8-2:**
- Bên trái là **Input links** gồm `Port 1` (gói màu đen), `Port 2` (gói xám đậm), `Port 3` (gói xám nhạt), và `Port 4` (gói trắng).
- Ở giữa là **Network switch** gồm **Switch fabric** (chuyển mạch chéo) và 4 **Output queues** tương ứng cho 4 cổng ra bên phải (**Output links**).
- Vì `Port 1`, `Port 2` và `Port 4` đồng loạt gửi gói tin tới `Port 3`, hàng đợi đầu ra (**Output queue**) của `Port 3` bị nhồi đầy ắp các gói đen, xám đậm và trắng xếp hàng chờ phát ra `Port 3` (`Output links`), trong khi `Port 1`, `Port 2`, `Port 4` đầu ra lại rất thưa thớt (chỉ có lác đác gói xám nhạt từ `Port 3` đi ra).

4 lớp hàng đợi gây độ trễ không giới hạn:
1. **Switch queue & Packet drop:** Khi nhiều node cùng gửi tới một đích, switch phải xếp hàng để đẩy từng gói ra dây đích (**network congestion**). Nếu hàng đợi đầy, gói tin bị **vứt bỏ (dropped)** và phải gửi lại — dù mạng vẫn hoàn toàn khỏe mạnh.
2. **OS CPU queue:** Khi gói tin tới máy đích, nếu tất cả nhân CPU đều đang bận, hệ điều hành phải giữ request trong hàng đợi cho tới khi ứng dụng rảnh.
3. **Virtualization pause:** Trên máy ảo (VM), hệ điều hành khách thường xuyên bị tạm dừng hàng chục mili-giây (*tens of milliseconds*) để hypervisor nhường nhân CPU cho VM khác. Trong lúc đó, VM không thể đọc dữ liệu mạng, buộc *virtual machine monitor* phải đệm (buffer) gói tin lại.
4. **TCP flow control (congestion avoidance / backpressure):** Bản thân TCP tự bóp tốc độ gửi ở phía máy gửi để tránh làm ngập đường truyền hoặc máy nhận, tạo thêm một lớp hàng đợi ngay từ trước khi dữ liệu kịp bước chân lên mạng. Ngoài ra, khi TCP không nhận được ACK trong thời gian timeout (tính theo RTT quan sát được), nó tự động phát lại; ứng dụng không thấy mất gói nhưng phải gánh trọn phần độ trễ chờ đợi đó.

### 4.2 TCP vs. UDP & Noisy Neighbors
- **TCP vs. UDP:** Các ứng dụng nhạy cảm độ trễ như gọi điện **VoIP** hay **videoconferencing** thường chọn **UDP** thay vì TCP. UDP không kiểm soát luồng và không phát lại gói mất — vì trong cuộc gọi, một gói âm thanh bị trễ thì lúc tới nơi cũng đã vô giá trị (quá giờ phát ra loa). Thay vào đó, ứng dụng chèn một khoảng im lặng ngắn và để... **con người tự retry** (*"Alo, nói lại giúp mình với, vừa bị rè tiếng!"*).
- **Noisy neighbors & Adaptive Timeouts:** Khi hệ thống chạy gần ngưỡng tải tối đa, hàng đợi phình to rất nhanh. Trong **public clouds** và **multi-tenant datacenters**, băng thông mạng, switch, NIC và CPU đều dùng chung; một khách hàng bên cạnh chạy batch **MapReduce** có thể làm nghẽn cả đường truyền (**noisy neighbor**). Do đó, không có giá trị timeout "chuẩn" cố định — ta phải đo đạc phân phối RTT thực tế trên nhiều máy qua thời gian dài, hoặc dùng cơ chế tự động điều chỉnh timeout theo độ biến thiên (**jitter**) như **Phi Accrual Failure Detector** (dùng trong **Akka** và **Cassandra**).

---

## 5. Mạng Đồng Bộ vs. Bất Đồng Bộ & Đánh Đổi Kinh Tế

Tại sao ta không làm mạng máy tính đáng tin cậy như **mạng điện thoại cố định truyền thống** (không phải di động hay VoIP), nơi cuộc gọi hầu như không bao giờ bị rớt hay trễ tiếng?

- **Mạng chuyển mạch kênh (Circuit-switched / Synchronous network):** Khi bạn gọi điện thoại (ví dụ mạng **ISDN** chạy cố định **4,000 frames/giây**), toàn bộ tuyến đường từ đầu này sang đầu kia sẽ **cấp phát cứng (reserve)** cho bạn một khe băng thông cố định (**16 bits/frame** mỗi chiều, tức đảm bảo gửi đúng 16 bits âm thanh mỗi **250 microseconds**). Không ai khác được dùng khe này khi cuộc gọi còn mở. Nhờ không có hàng đợi tại các router trung gian, mạng đạt được **bounded delay** (độ trễ tối đa cố định).
- **Mạng chuyển mạch gói (Packet-switched / Asynchronous network):** **Ethernet** và **IP** không có khái niệm *circuit*. Các gói TCP tận dụng cơ hội chiếm dụng bất kỳ băng thông nào đang rảnh. Chúng được tối ưu cho **bursty traffic** (lưu lượng giật cục: tải trang web, gửi email, truyền file — ta chỉ cần xong càng nhanh càng tốt chứ không cần tốc độ bit cố định). Nếu dùng *circuit* để truyền file, đoán băng thông quá thấp thì truyền chậm và lãng phí đường truyền, đoán quá cao thì không thiết lập được kênh.

Các nỗ lực lai ghép như **ATM (Asynchronous Transfer Mode)** (từng cạnh tranh với Ethernet thập niên 1980) hay **InfiniBand** (kiểm soát luồng đầu-cuối ở tầng link, nhưng vẫn có thể trễ khi nghẽn link), cùng với kỹ thuật **QoS (Quality of Service)** và **admission control**, có thể mô phỏng chuyển mạch kênh để đạt độ trễ giới hạn thống kê.

> [!important] Độ trễ biến thiên là bài toán kinh tế, không phải định luật tự nhiên
> Hãy tưởng tượng một sợi cáp điện thoại chứa được **10,000 cuộc gọi đồng thời**:
> - **Phân chia tài nguyên tĩnh (Static partitioning):** Nếu chỉ có 1 người gọi và 9,999 khe còn lại bỏ trống, bạn vẫn chỉ nhận đúng băng thông của 1 khe. Tốn kém vì hiệu suất sử dụng thấp (*lower utilization*), nhưng **đảm bảo độ trễ**.
> - **Phân chia tài nguyên động (Dynamic partitioning):** Internet chia sẻ băng thông động, các máy chen nhau đẩy gói tin lên dây và switch quyết định phát gói nào từng khoảnh khắc. CPU chia sẻ động giữa các thread/VM cũng tương tự. Cách này gây ra hàng đợi và độ trễ biến thiên, nhưng **tối đa hóa hiệu suất sử dụng phần cứng**, giúp mỗi byte truyền đi rẻ hơn rất nhiều.
>
> Hiện tại, các public cloud, multi-tenant datacenter và internet đều không bật QoS chặt chẽ; đa số hệ thống phi an toàn sinh mạng chọn **rẻ và kém ổn định** thay vì **đắt đỏ và đảm bảo tuyệt đối**. Vì vậy, phần mềm buộc phải giả định rằng nghẽn mạng, hàng đợi và độ trễ không giới hạn luôn có thể xảy ra.

---

## 6. Liên kết mở rộng
- Tiếp theo: [[03 - Unreliable Clocks and Process Pauses]] — Khi thời gian trên từng máy cũng không đáng tin và tiến trình có thể "ngủ quên" bất cứ lúc nào.
- Tổng quan chương: [[Ch08 - The Trouble with Distributed Systems]]
