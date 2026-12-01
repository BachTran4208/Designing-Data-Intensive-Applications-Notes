---
tags:
  - ddia
  - moc
  - distributed-systems
  - fault-tolerance
  - distributed-data
part: "Part II - Distributed Data"
chapter: "Ch08"
status: complete
aliases:
  - Chapter 8
  - The Trouble with Distributed Systems
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch05 - Replication]]"
  - "[[Ch06 - Partitioning]]"
  - "[[Ch07 - Transactions]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# Chapter 8: The Trouble with Distributed Systems

> [!important] Bức tranh toàn cảnh (The Big Picture)
> Trong các chương trước, chúng ta đã bàn về nhiều sự cố phân tán nhưng vẫn dưới góc nhìn khá lạc quan. Chương 8 đẩy sự bi quan lên cực độ: **giả định rằng bất cứ điều gì có thể hỏng thì chắc chắn sẽ hỏng**. Khác với máy tính đơn lẻ vận hành trong mô hình toán học tất định (*hoặc chạy đúng, hoặc sập hoàn toàn*), hệ thống phân tán phải đối mặt với **partial failure** (lỗi cục bộ bất định), **mạng gói tin không tin cậy** với độ trễ không giới hạn, **đồng hồ vật lý lệch lạc**, và **tiến trình tạm dừng bất ngờ** (*process pauses*). Để chế ngự sự hỗn loạn này, ta cần hiểu rõ **Quorum**, **Fencing Tokens**, **System Models**, và ranh giới giữa **Safety** và **Liveness** trước khi bước sang các thuật toán đồng thuận ở [[Ch09 - Consistency and Consensus]].

---

## Danh sách 4 Note chuyên sâu của Chương 8

1. [[01 - Faults and Partial Failures]]
   *Từ lạc quan sang bi quan tối đa; máy đơn lẻ (deterministic, total failure) vs. hệ thống phân tán (nondeterministic, partial failure, câu chuyện xe tải đâm HVAC của Coda Hale); Cloud Computing vs. Supercomputing/HPC (checkpoint & restart vs. fault tolerance, RDMA/Clos, commodity hardware); xây dựng hệ thống tin cậy từ thành phần kém tin cậy (ECC, IP/TCP).*
2. [[02 - Unreliable Networks]]
   *Shared-nothing & mạng gói tin bất đồng bộ; 6 kịch bản mất phản hồi (Figure 8-1); sự cố mạng thực tế (12 lỗi/tháng, lỗi con người, asymmetric NIC); phát hiện lỗi (TCP RST/FIN, HBase, ứng dụng phải tự xác nhận); timeouts & unbounded delays (Figure 8-2 switch queueing, cascading failure, TCP vs. UDP, noisy neighbors, Phi Accrual); mạng đồng bộ (ISDN circuit-switched) vs. bất đồng bộ (IP packet-switched) và đánh đổi kinh tế giữa độ trễ với hiệu suất sử dụng tài nguyên.*
3. [[03 - Unreliable Clocks and Process Pauses]]
   *Monotonic clock vs. Time-of-day clock (NTP slewing ±0.05%); 7 nguồn sai số NTP (200 ppm drift, forcible reset, firewall, 35 ms internet RTT, leap seconds & smearing, VM steal time); bẫy mất dữ liệu âm thầm của Last Write Wins (Figure 8-3) và vai trò Logical clocks; Confidence Interval & Google Spanner TrueTime API (~7 ms GPS/atomic); 7 nguyên nhân Process Pauses (stop-the-world GC, VM migration, thrashing, SIGSTOP); Hard real-time (RTOS) vs. mẹo né GC pause.*
4. [[04 - Knowledge, Truth, and Lies (System Models and Safety-Liveness)]]
   *Chân lý thuộc về đa số (Quorum > 50%, node bị chôn sống & node bật dậy sau GC); Leader, Lock và Fencing Tokens (Figure 8-4 lỗi HBase & Figure 8-5 ZooKeeper `zxid`/`cversion`); Byzantine Faults & Two/Byzantine Generals (hàng không vũ trụ, blockchain vs. datacenter, weak forms of lying); System Models (Synchronous, Partially synchronous, Asynchronous; Crash-stop, Crash-recovery, Byzantine); Safety vs. Liveness và khoảng cách với thực tế (amnesia, `exit(666)`).*

---

## Tổng kết Chương 8 (Chapter Summary — Theo mạch sách DDIA)

Trong chương này, chúng ta đã khảo sát hàng loạt vấn đề hóc búa có thể xảy ra trong hệ thống phân tán:

- **Mạng không tin cậy ([[02 - Unreliable Networks]]):** Bất cứ khi nào gửi một gói tin qua mạng, nó có thể bị mất hoặc bị trễ vô thời hạn. Tương tự, gói phản hồi cũng có thể bị mất hoặc trễ — vì thế nếu không nhận được hồi âm, bạn hoàn toàn không biết thông điệp đã tới nơi hay chưa.
- **Đồng hồ không tin cậy ([[03 - Unreliable Clocks and Process Pauses]]):** Đồng hồ của một node có thể lệch đáng kể so với các node khác (bất chấp mọi nỗ lực cấu hình NTP), có thể đột ngột nhảy tới hoặc nhảy lùi về quá khứ, và việc dựa vào nó rất nguy hiểm vì hầu hết hệ thống không cho bạn biết khoảng sai số (*confidence interval*) của đồng hồ.
- **Tiến trình tạm dừng bất ngờ:** Một tiến trình có thể bị tạm dừng một khoảng thời gian đáng kể tại bất kỳ điểm nào trong lúc thực thi (chẳng hạn do *stop-the-world garbage collector*), bị các node khác tuyên bố đã chết, rồi sau đó tỉnh lại mà không hề hay biết mình vừa bị đóng băng.

### 1. Partial Failure và Thách thức Phát hiện / Chịu Lỗi
Việc xảy ra các **partial failures** như vậy chính là đặc trưng định nghĩa nên hệ thống phân tán. Bất cứ khi nào phần mềm làm việc với các node khác, luôn tồn tại khả năng nó thỉnh thoảng thất bại, chậm bất thường, hoặc im lặng hoàn toàn rồi timeout. Trong hệ thống phân tán, ta phải xây dựng khả năng chịu đựng *partial failure* ngay trong phần mềm để hệ thống tổng thể vẫn chạy khi một số thành phần hỏng.

- **Khó phát hiện lỗi:** Bước đầu để chịu lỗi là phát hiện lỗi, nhưng ngay cả bước này cũng rất khó. Đa số hệ thống dựa vào **timeout**, nhưng timeout không phân biệt được lỗi mạng với lỗi node, và độ trễ mạng biến thiên dễ gây nghi ngờ oan (*false positive*). Tệ hơn, một node có thể rơi vào trạng thái **lê lết (limping)** chứ không chết hẳn — ví dụ một card mạng Gigabit đột ngột tụt băng thông xuống còn **1 Kb/s** do lỗi driver — loại node "dở sống dở chết" này còn khó xử lý hơn cả node sập hẳn.
- **Không có trạng thái dùng chung:** Khi đã phát hiện lỗi, việc chịu đựng nó cũng không dễ: không có biến toàn cục (*global variable*), không có bộ nhớ dùng chung (*shared memory*), không có tri thức chung. Các node thậm chí không thể thống nhất nổi *bây giờ là mấy giờ*, nói gì đến những thứ phức tạp hơn. Cách duy nhất để thông tin truyền đi là qua mạng không tin cậy. Các quyết định lớn không thể giao cho một node đơn lẻ mà phải huy động **quorum** cùng đồng thuận ([[04 - Knowledge, Truth, and Lies (System Models and Safety-Liveness)]]).

### 2. Máy Đơn Lẻ vs. Hệ Thống Phân Tán & Đánh Đổi Kinh Tế
Nếu bạn quen viết phần mềm trong sự hoàn hảo toán học tất định của một máy tính đơn lẻ, việc bước sang thực tế vật lý hỗn loạn của hệ thống phân tán sẽ là một cú sốc lớn. Ngược lại, các kỹ sư hệ thống phân tán thường coi một bài toán là "tầm thường" nếu nó giải được trên một máy — và thực tế ngày nay một máy đơn lẻ làm được rất nhiều việc. **Nếu bạn có thể tránh mở "chiếc hộp Pandora" phân tán và giữ mọi thứ trên một máy, thông thường rất đáng làm như vậy.** Tuy nhiên, mở rộng quy mô (*scalability*) không phải lý do duy nhất để dùng hệ thống phân tán: **chịu lỗi (fault tolerance)** và **độ trễ thấp theo địa lý (low latency)** là những mục tiêu quan trọng ngang hàng mà một node đơn lẻ không bao giờ đáp ứng được.

Chương này cũng lý giải rằng sự kém tin cậy của mạng, đồng hồ và tiến trình **không phải định luật tự nhiên bất biến**: hoàn toàn có thể đạt được đảm bảo thời gian thực cứng (*hard real-time*) và độ trễ mạng có giới hạn (*bounded delay*), nhưng cái giá phải trả là **chi phí rất đắt đỏ** và **hiệu suất sử dụng tài nguyên phần cứng thấp**. Đa số các hệ thống phi an toàn sinh mạng đều chọn phương án **rẻ và kém tin cậy** thay vì **đắt và tin cậy tuyệt đối**.

Cuối cùng, khác với **siêu máy tính (supercomputers)** vốn giả định phần cứng tin cậy nên hễ có một thành phần hỏng là phải dừng và khởi động lại toàn bộ, hệ thống phân tán có thể chạy mãi mãi không gián đoạn ở cấp độ dịch vụ vì mọi lỗi và bảo trì đều xử lý ở cấp độ từng node — ít nhất là về mặt lý thuyết (*trong thực tế, nếu một thay đổi cấu hình lỗi bị đẩy ra toàn bộ các node cùng lúc, nó vẫn có thể đánh gục cả hệ thống phân tán*).

> [!tip] Lời khuyên thực tiễn (Practical Takeaway)
> Đừng bao giờ thiết kế hệ thống phân tán dựa trên giả định lạc quan rằng mạng ổn định, đồng hồ khớp nhau hay tiến trình không bao giờ dừng. Hãy giữ hệ thống trên một máy đơn lẻ nếu chưa thực sự cần phân tán; khi bắt buộc phải phân tán, hãy dùng *monotonic clock* để đo timeout, không dùng *time-of-day clock* để phân xử thứ tự sự kiện, bảo vệ tài nguyên dùng chung bằng **fencing tokens** ở phía server, và đưa các kịch bản *partial failure* (rớt mạng, pause, node lê lết) vào kiểm thử định kỳ.

*(Chương 8 đã bày ra toàn bộ những rắc rối khắc nghiệt của hệ thống phân tán; trong [[Ch09 - Consistency and Consensus]], chúng ta sẽ chuyển sang các thuật toán và cam kết nhất quán được thiết kế để giải quyết chúng).*
