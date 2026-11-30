---
tags:
  - ddia
  - oltp
  - olap
  - data-warehouse
  - etl
  - star-schema
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - OLTP vs OLAP
  - Data Warehousing
  - Star Schema
  - Snowflake Schema
related:
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[07 - Column-Oriented Storage and Compression]]"
  - "[[08 - Materialized Views and Data Cubes]]"
  - "[[Ch10 - Batch Processing]]"
---

# 06 - OLTP vs OLAP and Data Warehousing

> [!important] Core Principle (Nguyên lý cốt lõi)
> Trong những ngày đầu, cùng một cơ sở dữ liệu SQL được dùng cho cả xử lý giao dịch lẫn phân tích kinh doanh. Nhưng từ cuối thập niên 1980 – đầu 1990, các doanh nghiệp nhận ra hai loại tải công việc này có mẫu truy cập hoàn toàn đối nghịch: **OLTP** bị giới hạn bởi **disk seek time** khi truy xuất vài bản ghi qua index, còn **OLAP** bị giới hạn bởi **disk bandwidth** khi quét hàng triệu đến hàng tỷ dòng. Sự phân tách này khai sinh ra kiến trúc **Data Warehouse** chuyên biệt.

---

## 1. Bối cảnh & Bài toán: Sự phân kỳ giữa OLTP và OLAP

Trong những ngày đầu của xử lý dữ liệu doanh nghiệp, một lệnh ghi vào database thường tương ứng với một giao dịch thương mại thực tế: bán một món hàng, đặt hàng nhà cung cấp, trả lương nhân viên. Khi database mở rộng sang các lĩnh vực không liên quan đến tiền bạc (bình luận blog, thao tác trong game, danh bạ), thuật ngữ **transaction** vẫn được giữ lại để chỉ một nhóm các thao tác đọc/ghi tạo thành một đơn vị logic. *(Lưu ý: "Transaction processing" ở đây không nhất thiết phải có đầy đủ tính chất ACID như sẽ bàn ở [[Ch07 - Transactions]]; nó chỉ mang nghĩa cho phép client đọc/ghi tương tác với độ trễ thấp, đối lập với các batch processing job chạy định kỳ mỗi ngày một lần ở [[Ch10 - Batch Processing]]).*

Ứng dụng tương tác kiểu này — nơi hệ thống tìm kiếm một số lượng nhỏ bản ghi theo key qua index và chèn/cập nhật theo thao tác người dùng — được gọi là **Online Transaction Processing (OLTP)**.

Ngược lại, các cơ sở dữ liệu ngày càng được dùng nhiều cho **phân tích dữ liệu (data analytics)** với mẫu truy cập hoàn toàn khác. Một truy vấn phân tích thường phải quét qua một lượng bản ghi khổng lồ, chỉ đọc một vài cột trên mỗi bản ghi, và tính toán các thống kê tổng hợp (*aggregate statistics* như `count`, `sum`, `average`) thay vì trả về dữ liệu thô. Ví dụ với một bảng giao dịch bán lẻ:
- *Tổng doanh thu của từng cửa hàng trong tháng Giêng là bao nhiêu?*
- *Chúng ta bán được nhiều chuối hơn bình thường bao nhiêu quả trong đợt khuyến mãi gần nhất?*
- *Thương hiệu thức ăn trẻ em nào thường được mua kèm với tã hiệu X nhất?*

Mẫu sử dụng tương tác phục vụ các chuyên viên phân tích (*business analysts*) và báo cáo hỗ trợ ra quyết định (*Business Intelligence*) này được gọi là **Online Analytic Processing (OLAP)**.

| Thuộc tính | Transaction Processing Systems (OLTP) | Analytic Systems (OLAP) |
| :--- | :--- | :--- |
| **Main read pattern** | Số lượng nhỏ bản ghi mỗi truy vấn, lấy ra theo key qua index. | Tổng hợp (*aggregate*) trên một số lượng cực lớn bản ghi. |
| **Main write pattern** | Ghi ngẫu nhiên (*random-access*), độ trễ thấp từ input người dùng. | Nạp theo lô (*bulk import / ETL*) hoặc luồng sự kiện (*event stream*). |
| **Primarily used by** | Người dùng cuối / khách hàng (qua web/mobile app). | Chuyên viên phân tích nội bộ (internal analyst) phục vụ ra quyết định. |
| **What data represents** | Trạng thái mới nhất của dữ liệu tại thời điểm hiện tại (*latest state*). | Lịch sử các sự kiện đã xảy ra theo dòng thời gian (*history of events*). |
| **Dataset size** | Gigabytes đến Terabytes. | Terabytes đến Petabytes. |
| **Bottleneck chính** | **Disk seek time** (tìm kiếm nhanh từng bản ghi riêng lẻ). | **Disk bandwidth** (băng thông đọc tuần tự lượng dữ liệu khổng lồ). |

---

## 2. Kiến trúc Data Warehouse & Quy trình ETL

Một doanh nghiệp lớn có thể vận hành hàng chục hệ thống OLTP độc lập nhau: hệ thống cho website khách hàng, hệ thống thanh toán tại quầy (POS) trong cửa hàng vật lý, quản lý tồn kho, lập lộ trình vận chuyển, quản lý nhà cung cấp, nhân sự... Mỗi hệ thống này đều phức tạp và đòi hỏi độ sẵn sàng cao cũng như độ trễ cực thấp vì chúng là xương sống của hoạt động kinh doanh.

Chính vì vậy, các quản trị viên cơ sở dữ liệu (DBA) luôn canh giữ rất chặt các hệ thống OLTP và từ chối cho chuyên viên phân tích chạy các câu truy vấn ad hoc trực tiếp lên đó — bởi các truy vấn phân tích thường rất tốn tài nguyên, quét phần lớn tập dữ liệu và có thể làm nghẽn hiệu năng của các giao dịch khách hàng đang chạy song song.

### Giải pháp: Tách riêng Data Warehouse qua quy trình ETL
Từ cuối thập niên 1980 – đầu 1990, các công ty bắt đầu tách việc phân tích sang một cơ sở dữ liệu riêng biệt gọi là **Data Warehouse**. Luồng dữ liệu từ các hệ thống tác nghiệp đi vào kho dữ liệu được minh họa trong Figure 3-8:

![[fig-3-08.png]]
*Figure 3-8: Phác thảo đơn giản hóa quy trình ETL đưa dữ liệu vào Data Warehouse.*

**Giải thích từng bước theo Figure 3-8:**
- Ở nửa trên là tầng **OLTP systems**, phục vụ trực tiếp các **Users** hàng ngày: `Customer` thao tác qua `Ecommerce site` (ghi vào `Sales DB`), `Warehouse worker` dùng `Stock-keeping app` (`Inventory DB`), và `Truck driver` dùng `Vehicle route planner` (`Geo DB`).
- Ở nửa dưới là tầng **OLAP systems**: Dữ liệu từ cả 3 cơ sở dữ liệu OLTP được trích xuất (**`extract`**) thông qua các bản dump định kỳ hoặc luồng cập nhật liên tục, đi qua các bước biến đổi (**`transform`**) để làm sạch và chuẩn hóa về một schema thống nhất, rồi nạp (**`load`**) vào **Data warehouse** (chứa bản sao chỉ đọc của toàn công ty). Lúc này, **Business analyst** có thể chạy các truy vấn (`query`) nặng trực tiếp trên Data warehouse mà hoàn toàn không ảnh hưởng tới `Sales DB`, `Inventory DB` hay `Geo DB`.
- *(Lưu ý: Các công ty nhỏ thường không có nhiều hệ thống OLTP và lượng dữ liệu đủ nhỏ để truy vấn trực tiếp trên SQL DB hoặc thậm chí phân tích bằng bảng tính, nên ít khi cần Data Warehouse).*

### Sự phân kỳ bên trong Engine dù dùng chung SQL
Trên bề mặt, một Data Warehouse và một OLTP RDBMS trông rất giống nhau vì cả hai đều dùng giao diện truy vấn **SQL** (rất phù hợp cho các công cụ BI trực quan hóa, *drill-down*, *slicing and dicing*). Tuy nhiên, phần lõi bên trong (*internals*) của chúng ngày càng khác biệt hoàn toàn. Ngay cả các sản phẩm hỗ trợ cả hai workload như **Microsoft SQL Server** hay **SAP HANA** thực chất cũng tách thành **hai storage engine và query engine riêng biệt** nằm dưới một giao diện SQL chung. Các nhà cung cấp Data Warehouse thương mại (như **Teradata, Vertica, SAP HANA, ParAccel / Amazon Redshift**) hay các dự án mã nguồn mở SQL-on-Hadoop (**Apache Hive, Spark SQL, Cloudera Impala, Presto, Apache Tajo, Apache Drill** — lấy cảm hứng từ **Google Dremel**) đều tối ưu hóa sâu cho mẫu truy cập OLAP.

---

## 3. Mô hình hóa dữ liệu phân tích: Star Schema vs. Snowflake Schema

Trong khi OLTP có sự đa dạng lớn về mô hình dữ liệu ([[Ch02 - Data Models and Query Languages]]), dữ liệu trong Data Warehouse lại tuân theo một khuôn mẫu chuẩn mực gọi là **Star Schema** (hay *Dimensional Modeling*). Hãy quan sát cấu trúc thực tế của một Star Schema cho hệ thống bán lẻ trong Figure 3-9:

![[fig-3-09.png]]
*Figure 3-9: Ví dụ về một Star Schema sử dụng trong Data Warehouse.*

### Giải thích cấu trúc Fact Table và Dimension Tables theo Figure 3-9
- **Fact Table (`fact_sales table` — nằm ở trung tâm):**
  - Mỗi dòng trong `fact_sales` đại diện cho **một sự kiện bán hàng xảy ra tại một thời điểm cụ thể** (nếu khách mua nhiều món cùng lúc, mỗi món thường là một dòng riêng; hoặc trong phân tích web, mỗi dòng là một lượt xem trang/click). Việc lưu ở mức sự kiện chi tiết giúp giữ tối đa sự linh hoạt cho mọi phép phân tích về sau, khiến bảng fact ở các tập đoàn như Apple, Walmart hay eBay có thể phình tới **hàng chục petabytes**.
  - Ba cột bên phải (`quantity`, `net_price`, `discount_price`) là các **thuộc tính đo lường** (chẳng hạn dòng 2 bán `3` sản phẩm với `net_price = 14.99` và `discount_price = 9.99`). Năm cột bên trái (`date_key`, `product_sk`, `store_sk`, `promotion_sk`, `customer_sk`) là các **khóa ngoại (foreign keys)** trỏ ra 5 bảng chiều xung quanh.
  - **Đặc điểm cấu trúc:** Các bảng trong Data Warehouse thường **rất rộng** — một fact table thực tế thường có **hơn 100 cột, đôi khi vài trăm cột**, nhưng mỗi truy vấn phân tích điển hình chỉ truy cập **4 hoặc 5 cột** cùng lúc (dữ liệu truy vấn rất thưa theo chiều ngang).
- **Dimension Tables (5 bảng chiều tỏa xung quanh):**
  - Đại diện cho các yếu tố **who, what, where, when, how, why** của sự kiện. Theo các mũi tên từ `fact_sales` trong hình:
    - `product_sk = 31` trỏ lên **`dim_product table`** (`sku: KA9511`, `description: Fish food`, `brand: Aquatech`, `category: Pet supplies`).
    - `store_sk = 3` trỏ lên **`dim_store table`** (`state: CA`, `city: Palo Alto`).
    - `promotion_sk = 19` trỏ xuống **`dim_promotion table`** (`name: Aquarium deal`, `ad_type: Direct mail`, `coupon_type: Leaflet`).
    - `customer_sk = 191` trỏ sang **`dim_customer table`** (`name: Bob`, `date_of_birth: 1961-09-02`).
    - `date_key = 140102` trỏ xuống **`dim_date table`** (`year: 2014`, `month: jan`, `day: 2`, `weekday: thu`, `is_holiday: no`) — việc tách ngày tháng thành dimension table cho phép mã hóa thêm thông tin ngữ cảnh như ngày lễ (`is_holiday: yes/no`) để dễ dàng so sánh doanh số ngày lễ và ngày thường.

### Star Schema vs. Snowflake Schema
Tên gọi **Star Schema** (*lược đồ hình sao*) bắt nguồn từ việc khi vẽ sơ đồ quan hệ, bảng Fact nằm ở chính giữa, bao quanh bởi các bảng Dimension tỏa ra các hướng giống như tia của một ngôi sao.

Một biến thể của mô hình này là **Snowflake Schema** (*lược đồ bông tuyết*), trong đó các bảng dimension được chia nhỏ tiếp thành các **subdimensions** (ví dụ tách riêng bảng `brand` và bảng `category`, để bảng `dim_product` tham chiếu tới chúng qua foreign key thay vì lưu trực tiếp dưới dạng chuỗi). **Snowflake schema có tính chuẩn hóa (normalized) cao hơn Star schema, nhưng Star schema thường được ưa chuộng hơn trong thực tế vì đơn giản và dễ viết truy vấn hơn cho các nhà phân tích.**
