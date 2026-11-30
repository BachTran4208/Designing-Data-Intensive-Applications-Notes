---
tags:
  - ddia
  - moc
  - encoding
  - evolution
  - dataflow
part: "Part I - Foundations of Data Systems"
chapter: "Ch04"
status: complete
aliases:
  - Chapter 4
  - Encoding and Evolution
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch01 - Reliable, Scalable, Maintainable]]"
  - "[[Ch02 - Data Models and Query Languages]]"
  - "[[Ch03 - Storage and Retrieval]]"
---

# Chapter 4: Encoding and Evolution

> [!important] Bức tranh toàn cảnh (The Big Picture)
> *"Everything changes and nothing stands still."* — Ứng dụng luôn tiến hóa theo thời gian. Khi triển khai **rolling upgrades** trên server hoặc chờ người dùng cập nhật app trên client, **code cũ, code mới, dữ liệu cũ và dữ liệu mới cùng tồn tại song song**. Để hệ thống vận hành trơn tru không downtime, kiến trúc sư phải làm chủ hai trục:
> 1. **Formats for Encoding Data (Định dạng mã hóa dữ liệu):** Chuyển đổi cấu trúc dữ liệu trong RAM thành chuỗi byte tự chứa (trên đĩa hoặc qua mạng) sao cho vừa gọn nhẹ, vừa đảm bảo **Backward compatibility** và **Forward compatibility**.
> 2. **Modes of Dataflow (Các luồng dữ liệu giữa các tiến trình):** Cách dữ liệu được encode/decode khi chảy qua **Databases**, **Services (REST/RPC)**, và **Asynchronous Message-Passing (Brokers/Actors)**.

---

## Danh sách 6 Note chuyên sâu của Chương 4

### Phần 1: Formats for Encoding Data
1. [[01 - Formats for Encoding Data (Language-Specific, JSON, XML, Binary)]]
   *Rolling upgrades, Backward & Forward compatibility, 4 nhược điểm của Language-specific formats (`pickle`, `java.io.Serializable`), bẫy của JSON/XML/CSV (số $> 2^{53}$, Base64), và Binary JSON (MessagePack — Figure 4-1).*
2. [[02 - Thrift and Protocol Buffers]]
   *Schema IDL, code generation, Thrift `BinaryProtocol` (59 bytes — Figure 4-2) vs. `CompactProtocol` (34 bytes — Figure 4-3), Protocol Buffers (33 bytes — Figure 4-4), varints, `repeated` fields, và quy tắc tiến hóa qua `field tags`.*
3. [[03 - Avro and The Merits of Schemas]]
   *Mã hóa không tag chỉ 32 bytes (Figure 4-5), phân giải `Writer's Schema` vs. `Reader's Schema` theo tên trường (Figure 4-6), `union` cho `null`, dynamically generated schemas, và 4 giá trị cốt lõi của định dạng dùng schema.*

### Phần 2: Modes of Dataflow
4. [[04 - Dataflow Through Databases]]
   *"Gửi thông điệp cho chính mình trong tương lai", bảo toàn unknown fields khi code cũ cập nhật bản ghi mới (Figure 4-7), nguyên lý **Data outlives code**, `ALTER TABLE` không viết lại dữ liệu cũ, và Archival Storage.*
5. [[05 - Dataflow Through Services (REST and RPC)]]
   *SOA/Microservices, REST vs. SOAP/WSDL, 6 lý do khiến lời gọi mạng (RPC) khác hoàn toàn lời gọi hàm cục bộ (phá bỏ ảo tưởng *location transparency*), gRPC/Finagle/Rest.li, và chiến lược tương thích + API versioning.*
6. [[06 - Message-Passing Dataflow (Async Brokers and Actors)]]
   *5 lợi thế của Message Broker (RabbitMQ, Kafka) so với RPC, giao tiếp một chiều bất đồng bộ, bảo toàn unknown fields khi republish, và Distributed Actor Frameworks (Akka, Orleans, Erlang OTP).*

---

## Tổng kết Chương 4 (Chapter Summary — Theo mạch sách DDIA)

Trong chương này, chúng ta đã xem xét nhiều cách khác nhau để biến đổi các cấu trúc dữ liệu trong bộ nhớ thành chuỗi byte trên mạng hoặc chuỗi byte trên đĩa. Quan trọng hơn cả hiệu năng hay dung lượng, **những chi tiết của các định dạng mã hóa này tác động trực tiếp đến kiến trúc ứng dụng và các lựa chọn triển khai (deployment) của bạn**.

### 1. Rolling Upgrades, Evolvability và Hai chiều Tương thích
- Nhiều dịch vụ hiện đại cần hỗ trợ **rolling upgrades** — triển khai phiên bản mới dần dần từng vài node một thay vì tắt toàn bộ hệ thống rồi bật lại cùng lúc. Rolling upgrades cho phép phát hành không downtime (khuyến khích các đợt release nhỏ, thường xuyên thay vì những đợt big-bang hiếm hoi và rủi ro) và giúp phát hiện sớm lỗi để rollback trước khi ảnh hưởng diện rộng. Tất cả những điều này phục vụ trực tiếp cho **evolvability** — khả năng dễ dàng thay đổi ứng dụng ([[Ch01 - Reliable, Scalable, Maintainable]]).
- Trong suốt quá trình rolling upgrade (hoặc vì nhiều lý do khác), ta bắt buộc phải giả định rằng **các node khác nhau đang chạy các phiên bản code khác nhau**. Do đó, mọi dữ liệu lưu chuyển trong hệ thống phải được mã hóa sao cho đảm bảo cả **backward compatibility** (code mới đọc được dữ liệu cũ) và **forward compatibility** (code cũ đọc được dữ liệu mới).

### 2. So sánh các nhóm Định dạng Mã hóa (Encoding Formats)
- **Định dạng đặc thù theo ngôn ngữ (Language-specific encodings):** Như `java.io.Serializable`, `pickle`, `Marshal` — bị trói chặt vào một ngôn ngữ lập trình duy nhất và thường thất bại trong việc cung cấp forward/backward compatibility (cùng với rủi ro bảo mật và hiệu năng kém).
- **Định dạng văn bản (Textual formats):** Như **JSON, XML, CSV** — rất phổ biến cho trao đổi dữ liệu liên tổ chức, khả năng tương thích phụ thuộc vào cách bạn sử dụng chúng. Chúng có các ngôn ngữ schema tùy chọn (nhưng phức tạp), và khá mơ hồ về kiểu dữ liệu (đặc biệt là số nguyên lớn $> 2^{53}$ và chuỗi nhị phân phải dùng Base64).
- **Định dạng nhị phân dựa trên Schema (Binary schema–driven formats):** Như **Thrift, Protocol Buffers, và Avro** — cho phép mã hóa cực kỳ nhỏ gọn, hiệu quả với ngữ nghĩa forward và backward compatibility được định nghĩa rành mạch. Schema đóng vai trò tài liệu sống luôn cập nhật, hỗ trợ kiểm tra tương thích trước khi deploy và sinh code kiểm tra kiểu lúc biên dịch cho ngôn ngữ kiểu tĩnh. Nhược điểm duy nhất là dữ liệu cần phải được giải mã qua schema thì con người mới đọc được.

### 3. Ba luồng dữ liệu chính (Modes of Dataflow)
Các định dạng mã hóa đóng vai trò then chốt trong ba kịch bản truyền dữ liệu phổ biến nhất:
1. **Databases ([[04 - Dataflow Through Databases]]):** Tiến trình ghi vào DB mã hóa dữ liệu và tiến trình đọc giải mã nó — nơi *data outlives code* và cần cẩn thận bảo toàn các trường lạ (*unknown fields*).
2. **RPC và REST APIs ([[05 - Dataflow Through Services (REST and RPC)]]):** Client mã hóa request, server giải mã request rồi mã hóa response, và cuối cùng client giải mã response — thường giả định server nâng cấp trước client.
3. **Asynchronous Message Passing ([[06 - Message-Passing Dataflow (Async Brokers and Actors)]]):** Các node giao tiếp thông qua **message brokers** hoặc **actors**, gửi cho nhau các thông điệp được mã hóa bởi bên gửi và giải mã bởi bên nhận.

Với một chút cẩn trọng trong thiết kế schema và lựa chọn định dạng, việc đạt được tương thích hai chiều và *rolling upgrades* là hoàn toàn khả thi — giúp ứng dụng của bạn tiến hóa nhanh chóng và triển khai liên tục một cách an toàn.
