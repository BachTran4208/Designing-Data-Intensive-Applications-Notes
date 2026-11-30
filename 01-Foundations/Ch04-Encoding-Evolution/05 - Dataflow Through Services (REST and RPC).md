---
tags:
  - ddia
  - dataflow
  - rest
  - soap
  - rpc
  - microservices
part: "Part I - Foundations of Data Systems"
chapter: "Ch04"
status: complete
aliases:
  - REST vs SOAP
  - RPC
  - Service-Oriented Architecture
  - Location Transparency
related:
  - "[[Ch04 - Encoding and Evolution]]"
  - "[[04 - Dataflow Through Databases]]"
  - "[[06 - Message-Passing Dataflow (Async Brokers and Actors)]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
  - "[[Ch11 - Stream Processing]]"
---

# 05 - Dataflow Through Services (REST and RPC)

> [!important] Core Principle (Nguyên lý cốt lõi)
> Khi các tiến trình giao tiếp qua mạng theo mô hình **Client–Server** (trong **SOA / Microservices** hoặc Web APIs), một lời gọi mạng (**RPC**) hoàn toàn khác về bản chất so với lời gọi hàm cục bộ trong cùng một tiến trình — ảo tưởng về **location transparency** là một sai lầm kiến trúc. Để tiến hóa độc lập, hệ thống dịch vụ thường dựa trên giả định **server được nâng cấp trước, client nâng cấp sau**: đòi hỏi *backward compatibility* ở request và *forward compatibility* ở response.

---

## 1. Bối cảnh: Clients, Servers, SOA & Microservices

Cách phổ biến nhất để các tiến trình giao tiếp qua mạng là phân chia hai vai trò: **Servers** (cung cấp một API qua mạng, gọi là *service*) và **Clients** (kết nối tới server để gửi request tới API đó). Trình duyệt web dùng HTTP/HTML/JSON (qua Ajax / `XMLHttpRequest`) hay ứng dụng di động kết nối tới backend đều hoạt động theo mô hình này.

Hơn thế nữa, **bản thân một server cũng có thể đóng vai trò client gọi tới một server khác** (ví dụ: web app server là client của database). Tư duy chia nhỏ một ứng dụng lớn thành các dịch vụ nhỏ theo từng miền chức năng gọi qua mạng này được gọi truyền thống là **Service-Oriented Architecture (SOA)**, và gần đây được tinh chỉnh dưới tên gọi **Microservices Architecture**.

- **Khác biệt giữa Service và Database:** Dù đều cho phép gửi và truy vấn dữ liệu, database cho phép chạy các câu truy vấn tùy ý (SQL/query language), còn **service chỉ phơi bày một API đặc thù theo nghiệp vụ (application-specific API)** với đầu vào/đầu ra được quy định chặt chẽ bởi logic nghiệp vụ — mang lại tính **đóng gói (encapsulation)** và kiểm soát phân quyền chi tiết.
- **Mục tiêu cốt lõi của Microservices:** Giúp ứng dụng dễ thay đổi và bảo trì hơn bằng cách cho phép từng dịch vụ **được sở hữu bởi một team riêng, triển khai và tiến hóa độc lập** mà không phải chờ phối hợp với các team khác. Điều này đồng nghĩa các phiên bản cũ và mới của server và client sẽ luôn chạy song song.

---

## 2. Web Services: REST vs. SOAP

Khi giao thức nền là HTTP, dịch vụ được gọi là **Web Service**, thường xuất hiện trong 3 ngữ cảnh: (1) app trên thiết bị người dùng gọi qua internet công cộng; (2) các service nội bộ trong cùng công ty/datacenter gọi nhau (đôi khi gọi là *middleware*); (3) hai hệ thống backend của hai tổ chức khác nhau trao đổi dữ liệu qua internet (ví dụ cổng thanh toán thẻ, OAuth).

Hai trường phái đối lập nhau trong thiết kế Web Service là **REST** và **SOAP**:
- **REST (Representational State Transfer):** Không phải là một giao thức, mà là một **triết lý thiết kế** xây dựng dựa trên chính các nguyên lý của HTTP: dùng định dạng dữ liệu đơn giản, dùng URL để định danh tài nguyên, tận dụng sẵn các tính năng của HTTP cho cache control, xác thực và đàm phán kiểu nội dung (*content type negotiation*). RESTful API ít phụ thuộc vào công cụ sinh code nặng nề và thường dùng **OpenAPI (Swagger)** để mô tả và tạo tài liệu.
- **SOAP:** Là một giao thức dựa trên **XML**; dù thường chạy trên HTTP nhưng lại cố tình né tránh hầu hết các tính năng của HTTP để tự mang theo cả một rừng chuẩn phức tạp (`WS-*`). API của SOAP được mô tả bằng **WSDL** (*Web Services Description Language*) vốn không dành cho người đọc trực tiếp mà phụ thuộc nặng vào IDE và code generation — gây khó khăn cho các ngôn ngữ không được vendor hỗ trợ và thường gặp lỗi tương thích giữa các hãng khác nhau. Do đó, ngoài các doanh nghiệp lớn lâu đời, SOAP đã thất thế hoàn toàn trước REST.

---

## 3. Vấn đề cốt lõi của RPC (Why Network Requests $\neq$ Local Function Calls)

Từ thập niên 1970, nhiều công nghệ như **Enterprise JavaBeans (EJB)**, **Java RMI** (chỉ dùng cho Java), **DCOM** (chỉ dùng cho Microsoft) hay **CORBA** (cực kỳ phức tạp và không hỗ trợ tương thích ngược/xuôi) đều theo đuổi mô hình **Remote Procedure Call (RPC)**: cố gắng ngụy trang một lời gọi dịch vụ qua mạng sao cho trông giống hệt việc **gọi một hàm cục bộ (local function call)** trong cùng tiến trình — một sự trừu tượng hóa gọi là **location transparency**.

> [!warning] Tại sao Location Transparency là một sai lầm nền tảng?
> Một yêu cầu qua mạng khác biệt một trời một vực so với lời gọi hàm cục bộ ở **6 điểm chí mạng**:
> 1. **Thất bại khó lường:** Lời gọi hàm cục bộ luôn dự đoán được (thành công hoặc lỗi tùy tham số). Lời gọi mạng có thể mất gói tin giữa đường hoặc máy đích bị chậm/sập ngoài tầm kiểm soát của bạn $\rightarrow$ buộc phải dự trù cơ chế **retry**.
> 2. **Timeout không rõ kết quả:** Hàm cục bộ trả về kết quả, ném ngoại lệ, hoặc treo vĩnh viễn. Lời gọi mạng có thêm kết cục thứ tư: **timeout** — bạn hoàn toàn không biết request đã tới được server hay chưa hay mới rớt trên đường đi ([[Ch08 - The Trouble with Distributed Systems]]).
> 3. **Rủi ro thực thi trùng lặp khi Retry:** Nếu request thực chất đã tới server và chỉ có *response* bị rớt trên đường về, việc retry sẽ khiến hành động bị thực hiện **nhiều lần** — trừ khi giao thức có cơ chế chống trùng lặp (**idempotence**, [[Ch11 - Stream Processing]]).
> 4. **Độ trễ biến thiên dữ dội:** Hàm cục bộ có thời gian chạy gần như cố định. Lời gọi mạng chậm hơn nhiều và dao động cực lớn: lúc mạng thông thoáng mất dưới 1 ms, lúc nghẽn mạng hoặc server quá tải có thể mất hàng giây cho cùng một thao tác.
> 5. **Không thể truyền con trỏ bộ nhớ:** Hàm cục bộ truyền tham chiếu (pointer) trong RAM cực nhanh; lời gọi mạng bắt buộc phải **encode toàn bộ tham số thành chuỗi byte**, gây tốn kém với object lớn.
> 6. **Dịch kiểu dữ liệu giữa các ngôn ngữ:** Client và server có thể viết bằng hai ngôn ngữ khác nhau; RPC framework phải ép kiểu qua lại rất gượng gạo (như lỗi JavaScript với số nguyên $> 2^{53}$).

### Hướng đi mới của RPC hiện đại
Dù có nhiều vấn đề, RPC vẫn không biến mất mà tiến hóa thành thế hệ mới **thừa nhận sự khác biệt của mạng** thay vì giấu diếm nó: **gRPC** (dùng Protocol Buffers, hỗ trợ streaming), **Finagle** (dùng Thrift, dùng *Futures/Promises* để biểu diễn các tác vụ bất đồng bộ có thể lỗi và gọi song song nhiều service), **Rest.li** (JSON over HTTP + Futures), và Avro RPC. Các framework này cũng thường tích hợp **service discovery** để client tìm ra IP và port của service.

Về vị trí sử dụng: **REST** thống trị các **Public APIs** nhờ dễ debug trực tiếp bằng trình duyệt hay `curl`, hỗ trợ mọi ngôn ngữ và hệ sinh thái công cụ khổng lồ (cache, load balancer, proxy). Trong khi đó, các **RPC framework nhị phân** tập trung tối ưu hiệu năng cho giao tiếp **nội bộ giữa các dịch vụ trong cùng một tổ chức / datacenter**.

---

## 4. Mã hóa & Tiến hóa Schema trong RPC

So với database (nơi dữ liệu cũ nằm trên đĩa nhiều năm), việc giao tiếp qua RPC có một giả định đơn giản hóa rất hữu ích: **toàn bộ các server thường được cập nhật lên phiên bản mới trước, sau đó mới đến các client**.
- Do đó, bạn chỉ cần **Backward compatibility cho Requests** (server mới đọc được request từ client cũ) và **Forward compatibility cho Responses** (client cũ đọc được response từ server mới).
- Tính chất tương thích này kế thừa trực tiếp từ định dạng encoding sử dụng bên dưới (Thrift, gRPC/Protobuf, Avro RPC, hay RESTful JSON với quy ước thêm tham số optional ở request và thêm trường mới ở response).

**Thách thức khi vượt ranh giới tổ chức:** Với các Public API, nhà cung cấp dịch vụ không thể ép khách hàng nâng cấp client, nên phải duy trì tương thích trong thời gian rất dài (thậm chí vô thời hạn). Nếu buộc phải thay đổi phá vỡ tương thích (*breaking change*), nhà cung cấp phải chạy **song song nhiều phiên bản API** — và client chỉ định phiên bản mong muốn qua URL (`/v1/`, `/v2/`), HTTP `Accept` header, hoặc lưu cấu hình phiên bản API gắn với từng `API key` ở phía server (như cách Stripe thực hiện).
