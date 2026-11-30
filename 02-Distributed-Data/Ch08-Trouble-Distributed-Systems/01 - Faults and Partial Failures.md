---
tags:
  - ddia
  - distributed-systems
  - partial-failure
  - fault-tolerance
  - cloud-computing
part: "Part II - Distributed Data"
chapter: "Ch08"
status: complete
aliases:
  - Faults and Partial Failures
  - Partial Failure
  - Cloud Computing vs Supercomputing
related:
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[02 - Unreliable Networks]]"
  - "[[03 - Unreliable Clocks and Process Pauses]]"
  - "[[04 - Knowledge, Truth, and Lies (System Models and Safety-Liveness)]]"
  - "[[Ch05 - Replication]]"
  - "[[Ch09 - Consistency and Consensus]]"
---

# 01 - Faults and Partial Failures

> [!important] Core Principle (Nguyên lý cốt lõi)
> Phần mềm chạy trên một máy đơn lẻ hoạt động trong một **mô hình hệ thống lý tưởng hóa (idealized system model)** mang tính tất định (*deterministic*): hoặc chạy đúng hoàn toàn, hoặc sập hoàn toàn (*total failure*). Ngược lại, hệ thống phân tán phải đối mặt với thực tế vật lý hỗn loạn và **lỗi cục bộ (partial failure)** mang tính bất định (*nondeterministic*): một phần hệ thống hỏng theo cách khó lường trong khi phần còn lại vẫn chạy bình thường, thậm chí ta không thể biết chắc một thao tác có thành công hay chưa.

---

## 1. Từ Sự Lạc Quan Đến Chủ Nghĩa Bi Quan Tối Đa

Trong các chương trước ([[Ch05 - Replication]], [[Ch06 - Partitioning]], [[Ch07 - Transactions]]), chúng ta đã thảo luận nhiều tình huống lỗi như replica failover, replication lag, hay weak isolation levels. Tuy nhiên, Martin Kleppmann nhấn mạnh rằng những thảo luận đó vẫn còn **quá lạc quan**. Ở Chương 8, chúng ta chuyển sự bi quan lên mức tối đa: **giả định rằng bất cứ điều gì có thể hỏng thì chắc chắn sẽ hỏng** (*anything that can go wrong will go wrong*), ngoại trừ lỗi Byzantine (sẽ xét riêng ở [[04 - Knowledge, Truth, and Lies (System Models and Safety-Liveness)]]).

Viết phần mềm cho hệ thống phân tán khác hoàn toàn về bản chất so với viết phần mềm trên một máy tính đơn lẻ:
- **Trên một máy tính đơn lẻ (Single Computer):** Khi phần cứng hoạt động bình thường, cùng một phép toán luôn cho ra cùng một kết quả (*deterministic*). Nếu có lỗi phần cứng (như hỏng bộ nhớ RAM hay lỏng cáp), hậu quả thường là **sập toàn bộ hệ thống** (*total system failure* — như *kernel panic* trên Linux hay *blue screen of death* trên Windows). Đây là **lựa chọn thiết kế có chủ đích** từ thuở sơ khai của máy tính số: thà cho máy sập hoàn toàn còn hơn để nó trả về kết quả sai, vì kết quả sai rất khó phát hiện và xử lý. Nhờ vậy, máy tính đơn lẻ che giấu sự hỗn loạn vật lý bên dưới để cung cấp một mô hình toán học hoàn hảo cho lập trình viên.
- **Trên hệ thống phân tán (Distributed Systems):** Khi phần mềm chạy trên nhiều máy kết nối qua mạng, không còn mô hình lý tưởng nào nữa — ta buộc phải đối mặt trực tiếp với thế giới vật lý. Coda Hale từng kể lại những sự cố thực tế trong datacenter: *network partition* kéo dài trong một DC, hỏng PDU (*power distribution unit*), hỏng switch, cả rack mất điện ngẫu nhiên, sập backbone toàn DC, mất điện toàn DC, và thậm chí **một tài xế bị hạ đường huyết đâm chiếc xe bán tải Ford thẳng vào hệ thống điều hòa (HVAC) của datacenter**.

Hệ quả cốt lõi là **Partial Failure (Lỗi cục bộ)** và **Nondeterminism (Tính bất định)**: một phần hệ thống có thể hỏng hóc khó lường trong khi các phần khác vẫn chạy bình thường. Khi thực hiện bất kỳ thao tác nào liên quan đến nhiều node qua mạng, lúc thì nó thành công, lúc thì thất bại ngẫu nhiên — và tệ hơn, vì thời gian truyền tin qua mạng cũng bất định, bạn **thậm chí không biết thao tác đó đã thành công hay chưa**.

---

## 2. Cloud Computing vs. Supercomputing (HPC)

Có hai triết lý trái ngược nhau ở hai đầu quang phổ khi xây dựng hệ thống tính toán quy mô lớn:

| Tiêu chí | Supercomputing (HPC) | Cloud Computing / Internet Services |
| :--- | :--- | :--- |
| **Bài toán tiêu biểu** | Tính toán khoa học nặng (dự báo thời tiết, mô phỏng động lực học phân tử) chạy theo batch (offline). | Dịch vụ internet trực tuyến (online), phải phục vụ người dùng với độ trễ thấp tại mọi thời điểm. |
| **Cách xử lý lỗi** | Định kỳ lưu trạng thái (**checkpoint**) xuống đĩa bền vững. Nếu 1 node hỏng, **dừng toàn bộ cluster**, sửa node hỏng rồi chạy lại từ checkpoint gần nhất. Tức là **nâng cấp partial failure thành total failure** (giống *kernel panic*). | Không thể dừng cả dịch vụ để sửa. Phải **chịu đựng lỗi cục bộ (fault tolerance)** ở cấp độ phần mềm để hệ thống tiếp tục phục vụ liên tục. |
| **Phần cứng & Chi phí** | Phần cứng chuyên dụng, độ tin cậy mỗi node rất cao; giao tiếp qua bộ nhớ dùng chung (*shared memory*) và **RDMA**. | Máy tính phổ thông (*commodity machines*) trong các datacenter đa người dùng (*multi-tenant*): hiệu năng tương đương với chi phí rẻ hơn nhờ quy mô, nhưng **tỷ lệ hỏng hóc cao hơn**. |
| **Kiến trúc mạng** | Mạng chuyên dụng như *multi-dimensional meshes* và *toruses* tối ưu cho luồng giao tiếp biết trước của HPC. | Mạng IP và Ethernet bố trí theo **Clos topologies** để đạt băng thông phân đôi (*bisection bandwidth*) cao. Nếu phân tán địa lý thì đi qua internet công cộng chậm và kém tin cậy. |
| **Tác động của quy mô** | Trong hệ thống hàng nghìn node, luôn có thứ gì đó đang hỏng. Nếu cứ có lỗi là dừng toàn bộ để khôi phục, hệ thống sẽ tốn phần lớn thời gian để recover thay vì làm việc có ích. | Chịu lỗi ở cấp node mang lại lợi ích vận hành lớn: có thể **rolling upgrade** từng node không downtime, hoặc trên cloud chỉ cần kill một VM chạy chậm và xin cấp VM mới. |

> [!warning] Bài học cho hệ thống nhỏ và vừa
> Ngay cả khi hệ thống của bạn chỉ có vài node, đừng ngây thơ cho rằng lỗi hiếm khi xảy ra rồi cầu mong mọi thứ êm đẹp. Trước sau gì một thành phần cũng sẽ hỏng. Xử lý lỗi phải là một phần của thiết kế phần mềm ngay từ đầu, và bạn cần **chủ động giả lập các kịch bản lỗi** trong môi trường kiểm thử (như triết lý *Chaos Monkey*) để biết chắc hệ thống phản ứng ra sao. Trong hệ thống phân tán, **sự nghi ngờ, bi quan và cảnh giác cao độ (paranoia) luôn mang lại quả ngọt**.

---

## 3. Xây Dựng Hệ Thống Tin Cậy Từ Các Thành Phần Kém Tin Cậy

Thoạt nghe có vẻ nghịch lý — trực giác thường mách bảo rằng một hệ thống chỉ có thể tin cậy ngang bằng mắt xích yếu nhất của nó. Nhưng khoa học máy tính từ lâu đã chứng minh điều ngược lại (John von Neumann, 1956): ta hoàn toàn có thể **xây dựng một hệ thống tin cậy hơn từ các thành phần nền kém tin cậy hơn**:

1. **Error-correcting codes (Mã sửa lỗi):** Cho phép truyền dữ liệu số chính xác qua kênh truyền vật lý thỉnh thoảng bị lật bit (ví dụ nhiễu sóng vô tuyến trên mạng không dây).
2. **IP và TCP:** Giao thức **IP** vốn không tin cậy — nó có thể làm rơi, trễ, nhân bản hoặc đảo lộn thứ tự gói tin. **TCP** xây dựng một tầng vận chuyển tin cậy hơn ở phía trên IP: tự động phát lại gói tin bị mất, loại bỏ gói trùng lặp, và sắp xếp lại gói tin đúng thứ tự ban đầu.

Tuy nhiên, **luôn có giới hạn** cho mức độ tin cậy tăng thêm này:
- Mã sửa lỗi chỉ xử lý được một số lượng nhỏ lỗi đơn bit; nếu tín hiệu bị nhiễu nặng vượt ngưỡng dung lượng kênh truyền (*Shannon limit*), dữ liệu không thể qua được.
- **TCP** che giấu được mất gói, trùng gói và đảo thứ tự, nhưng **không thể xóa bỏ độ trễ mạng** (*network delays*).

Dù tầng trên không hoàn hảo tuyệt đối, nó vẫn vô cùng hữu ích vì đã gánh bớt các lỗi cấp thấp lắt nhắt, giúp các lỗi còn lại dễ suy luận và xử lý hơn ở tầng ứng dụng (liên hệ nguyên lý *End-to-End Argument*).

---

## 4. Liên kết mở rộng
- Tiếp theo: [[02 - Unreliable Networks]] — Tại sao mạng bất đồng bộ không bao giờ đảm bảo thời gian phản hồi.
- Tổng quan chương: [[Ch08 - The Trouble with Distributed Systems]]
- Mục lục chính: [[DDIA - Master Index]]
