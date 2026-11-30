---
tags:
  - ddia
  - dataflow
  - message-broker
  - kafka
  - actor-model
  - asynchronous
part: "Part I - Foundations of Data Systems"
chapter: "Ch04"
status: complete
aliases:
  - Message-Passing Dataflow
  - Message Brokers
  - Distributed Actor Frameworks
related:
  - "[[Ch04 - Encoding and Evolution]]"
  - "[[04 - Dataflow Through Databases]]"
  - "[[05 - Dataflow Through Services (REST and RPC)]]"
  - "[[Ch11 - Stream Processing]]"
---

# 06 - Message-Passing Dataflow (Async Brokers and Actors)

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Asynchronous Message-Passing** nằm ở khoảng giữa RPC và Databases: thông điệp được gửi tới tiến trình khác với độ trễ thấp như RPC, nhưng không đi qua kết nối mạng trực tiếp mà đi qua một trạm trung gian là **Message Broker** (lưu trữ tạm thời như database). Kiến trúc này **tách rời (decouple)** hoàn toàn bên gửi và bên nhận, tăng độ tin cậy nhờ buffer và tự động gửi lại, nhưng vẫn đòi hỏi **backward & forward compatibility** nếu muốn deploy các service độc lập.

---

## 1. Bối cảnh & 5 Lợi thế của Message Broker so với Direct RPC

Nếu trong REST/RPC, một tiến trình gửi request và chờ phản hồi nhanh nhất có thể; còn trong Database, một tiến trình ghi dữ liệu để tiến trình khác đọc lại sau này — thì các hệ thống truyền thông điệp bất đồng bộ (**asynchronous message-passing**) kết hợp cả hai thế giới: client gửi đi một thông điệp (*message*) và thông điệp đó được chuyển tới tiến trình khác với độ trễ thấp thông qua một trung gian gọi là **message broker** (hay *message queue*, *message-oriented middleware*).

So với việc gọi RPC trực tiếp, sử dụng Message Broker mang lại **5 lợi thế kiến trúc quan trọng**:
1. **Đóng vai trò bộ đệm (Buffer):** Nếu bên nhận tạm thời sập hoặc đang quá tải, broker giữ thông điệp lại giúp tăng độ tin cậy cho toàn hệ thống.
2. **Tự động gửi lại (Automatic Redelivery):** Nếu tiến trình nhận bị crash giữa chừng khi đang xử lý, broker có thể tự động giao lại thông điệp cho một tiến trình khác, tránh mất dữ liệu.
3. **Không cần biết địa chỉ mạng (IP/Port):** Bên gửi không cần biết IP hay port của bên nhận — đặc biệt hữu ích trong môi trường cloud nơi các máy ảo/container liên tục bật tắt và thay đổi địa chỉ.
4. **Phân phối một-nhiều (Fan-out):** Một thông điệp gửi lên có thể được phân phối đồng thời tới nhiều bên nhận khác nhau.
5. **Tách rời logic (Logical Decoupling):** Bên gửi chỉ việc xuất bản (*publish*) thông điệp và không cần quan tâm ai sẽ tiêu thụ (*consume*) nó hoặc có bao nhiêu bên tiêu thụ.

Điểm khác biệt cốt lõi so với RPC là giao tiếp qua message broker thường là **một chiều (one-way)** và **bất đồng bộ (asynchronous)**: bên gửi bắn thông điệp đi rồi quên (*fire and forget*), không ngồi chờ phản hồi (nếu cần trả lời, bên nhận thường gửi lại qua một kênh/queue riêng).

---

## 2. Message Brokers & Tiến hóa Schema trên Topic/Queue

Thị trường message broker trước đây bị thống trị bởi các phần mềm thương mại đắt đỏ (TIBCO, IBM WebSphere, webMethods), nhưng hiện nay các hệ thống mã nguồn mở như **RabbitMQ, ActiveMQ, HornetQ, NATS** và **Apache Kafka** đã trở nên phổ biến rộng rãi (sẽ so sánh chi tiết ở [[Ch11 - Stream Processing]]).

- **Cơ chế vận hành:** Một tiến trình gửi thông điệp tới một **queue** hoặc **topic** định danh, và broker đảm bảo giao thông điệp đó tới một hoặc nhiều **consumers / subscribers** của queue/topic đó. Có thể có nhiều *producers* và nhiều *consumers* cùng hoạt động trên một topic. Một consumer sau khi xử lý xong có thể tiếp tục publish thông điệp mới sang một topic khác (tạo thành chuỗi xử lý stream) hoặc gửi vào một *reply queue* để mô phỏng mô hình request/response giống RPC.
- **Tính trung lập về Encoding & Evolution:** Hầu hết message broker không ép buộc một mô hình dữ liệu cụ thể — một message đơn thuần là một chuỗi byte kèm ít metadata, nên bạn có thể dùng bất kỳ định dạng encoding nào. Nếu sử dụng một định dạng hỗ trợ cả *backward* và *forward compatibility* (như Avro, Protobuf, Thrift), bạn đạt được sự linh hoạt tối đa: có thể nâng cấp và deploy *producers* và *consumers* hoàn toàn độc lập theo bất kỳ thứ tự nào.

> [!warning] Cảnh báo mất trường dữ liệu khi Consumer tái xuất bản (Republish)
> Nếu một consumer đọc thông điệp từ Topic A, giải mã vào model object rồi **tái xuất bản (republish)** thông điệp đó sang Topic B, bạn phải hết sức cẩn thận **bảo toàn các trường chưa biết (unknown fields)** — tránh lặp lại chính xác lỗi mất trường `photoURL` đã phân tích trong [[04 - Dataflow Through Databases|Figure 4-7]]!

---

## 3. Distributed Actor Frameworks (Akka, Orleans, Erlang OTP)

**Actor model** là một mô hình lập trình cho xử lý đồng thời (*concurrency*) trong một tiến trình đơn lẻ: thay vì lập trình trực tiếp với threads (và phải vật lộn với race conditions, locking, deadlock), logic được đóng gói vào các **actors**. Mỗi actor đại diện cho một client hoặc thực thể, sở hữu trạng thái cục bộ riêng (không chia sẻ với bất kỳ actor nào khác), xử lý mỗi lần đúng 1 thông điệp (nên không lo tranh chấp thread), và giao tiếp với các actor khác bằng cách gửi/nhận các thông điệp bất đồng bộ (lưu ý: việc giao nhận thông điệp không được đảm bảo 100% trong mọi kịch bản lỗi).

Trong **Distributed Actor Frameworks**, mô hình này được mở rộng ra nhiều máy (nodes) khác nhau: cùng một cơ chế truyền thông điệp được sử dụng bất kể người gửi và người nhận nằm trên cùng một node hay khác node — nếu khác node, framework tự động encode thông điệp thành chuỗi byte, gửi qua mạng và decode ở đầu bên kia.

- **Tại sao Location Transparency hoạt động tốt hơn ở Actor Model so với RPC?** Bởi vì ngay từ trong thiết kế nội bộ một tiến trình, Actor model **đã mặc định giả định rằng thông điệp có thể bị mất**. Do đó, dù độ trễ qua mạng cao hơn trong cùng tiến trình, không có sự mâu thuẫn triết lý nền tảng nào giữa giao tiếp cục bộ và giao tiếp từ xa như ở RPC.

### Vấn đề Rolling Upgrades trên 3 Distributed Actor Frameworks phổ biến
Dù tích hợp sẵn message broker và actor model vào làm một, nếu bạn muốn thực hiện **rolling upgrades** trên cụm actor phân tán, bạn vẫn phải đối mặt với bài toán *forward* và *backward compatibility* (khi node mới gửi message cho node cũ và ngược lại):
- **Akka:** Mặc định sử dụng *Java built-in serialization* (vốn không hỗ trợ tương thích ngược/xuôi), nhưng bạn hoàn toàn có thể thay thế bằng **Protocol Buffers** để thực hiện rolling upgrades an toàn.
- **Microsoft Orleans:** Mặc định dùng định dạng mã hóa tùy chỉnh **không hỗ trợ rolling upgrades**; để nâng cấp phiên bản mới, bạn phải dựng một cluster mới song song, chuyển traffic từ cluster cũ sang cluster mới rồi mới tắt cluster cũ (hoặc tự viết plugin serialization riêng).
- **Erlang OTP:** Dù sở hữu rất nhiều tính năng thiết kế cho độ sẵn sàng cao (*high availability*), việc thay đổi schema của *record* trong Erlang lại khó khăn đến bất ngờ — rolling upgrades khả thi nhưng phải lên kế hoạch cực kỳ cẩn thận (kiểu dữ liệu `maps` giống JSON ra mắt ở Erlang R17 năm 2014 giúp cải thiện vấn đề này).
