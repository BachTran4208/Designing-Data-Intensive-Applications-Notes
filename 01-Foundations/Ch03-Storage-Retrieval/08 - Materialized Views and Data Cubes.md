---
tags:
  - ddia
  - olap
  - materialized-view
  - data-cube
  - aggregation
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - Materialized Views
  - Data Cubes
  - OLAP Cubes
related:
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[06 - OLTP vs OLAP and Data Warehousing]]"
  - "[[07 - Column-Oriented Storage and Compression]]"
---

# 08 - Materialized Views and Data Cubes

> [!important] Core Principle (Nguyên lý cốt lõi)
> Khi nhiều truy vấn phân tích liên tục dùng chung một vài phép tổng hợp (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), việc lặp đi lặp lại thao tác quét hàng tỷ dòng dữ liệu thô là rất lãng phí. **Materialized Views** và trường hợp đặc biệt của nó — **Data Cubes (OLAP Cubes)** — đóng vai trò là lớp bộ nhớ đệm tính toán trước (*precomputed aggregates*) giúp truy vấn đọc đạt tốc độ gần như $O(1)$, nhưng phải đánh đổi bằng chi phí cập nhật khi ghi và sự đánh mất tính linh hoạt trên dữ liệu thô.

---

## 1. Bối cảnh & Phân biệt: Virtual View vs. Materialized View

Không phải mọi Data Warehouse đều bắt buộc là column store (một số hệ thống vẫn dùng row-oriented hoặc kiến trúc khác), nhưng dù dùng kiến trúc lưu trữ nào, các hệ thống phân tích đều thường xuyên phải chạy các hàm tổng hợp (*aggregate functions* như `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`). Nếu hàng trăm báo cáo và truy vấn khác nhau đều cần tính lại cùng một giá trị tổng hợp đó, ý tưởng tự nhiên nảy ra là: *Tại sao không tính trước và lưu đệm (cache) kết quả của những phép đếm hoặc phép cộng hay dùng nhất?*

Trong mô hình dữ liệu quan hệ, cơ chế tạo ra lớp cache này là **Materialized View**. Về cú pháp, nó thường được định nghĩa giống hệt một **Virtual View** (standard view) thông thường — một đối tượng trông giống bảng chứa kết quả của một câu truy vấn — nhưng bản chất vận hành bên dưới hoàn toàn khác biệt:

| Đặc điểm | Virtual View (Standard View) | Materialized View |
| :--- | :--- | :--- |
| **Bản chất lưu trữ** | Chỉ là một **shortcut** (bí danh) để viết câu truy vấn gọn hơn. Không tồn tại dữ liệu vật lý riêng. | Là một **bản sao vật lý thực sự (actual copy)** của kết quả truy vấn, được ghi trực tiếp xuống đĩa. |
| **Cơ chế khi đọc** | SQL engine tự động bung (*expand*) view thành câu truy vấn gốc và thực thi lại toàn bộ trên dữ liệu thô ngay tại thời điểm đọc. | Đọc thẳng kết quả đã được tính toán và lưu sẵn trên đĩa $\rightarrow$ phản hồi cực nhanh. |
| **Tác động lên lệnh Ghi** | Không ảnh hưởng (chi phí cập nhật bằng 0). | Vì là một bản sao phi chuẩn hóa (*denormalized copy*), **mỗi khi dữ liệu gốc thay đổi, Materialized View bắt buộc phải được cập nhật lại** (tự động bởi database hoặc định kỳ). |

> [!warning] Tại sao Materialized View hiếm khi xuất hiện trong OLTP?
> Việc phải đồng bộ cập nhật các Materialized View mỗi khi bảng gốc có thay đổi khiến **thao tác ghi trở nên đắt đỏ hơn đáng kể**. Do đó, Materialized View gần như không được dùng trong các hệ thống OLTP vốn có tần suất ghi cao. Chúng chỉ thực sự phát huy giá trị trong các Data Warehouse thiên về đọc (*read-heavy*), nơi dữ liệu được nạp theo lô và phục vụ lượng lớn truy vấn phân tích lặp lại.

---

## 2. Cơ chế hoạt động của Data Cubes (OLAP Cubes)

Một dạng đặc biệt rất phổ biến của Materialized View trong thế giới phân tích được gọi là **Data Cube** (hay **OLAP Cube**). Về bản chất, nó là một **lưới đa chiều chứa các giá trị tổng hợp được nhóm theo các chiều (dimensions) khác nhau**. Hãy quan sát cơ chế tính tổng hợp theo hai chiều `date_key` và `product_sk` trong Figure 3-12:

![[fig-3-12.png]]
*Figure 3-12: Hai chiều của một Data Cube, tổng hợp dữ liệu bằng phép cộng (`SUM(net_price)`).*

**Giải thích từng bước theo Figure 3-12:**
- **Từ 2 chiều đến Hypercube đa chiều:** Trong bảng lưới 2 chiều này, trục dọc là `date_key` (`140101`, `140102`, `140103`, `140104`...) và trục ngang là `product_sk` (`32`, `33`, `34`, `35`...). Mỗi ô (*cell*) bên trong chứa giá trị tổng hợp sẵn (`SUM(net_price)`) cho đúng cặp tọa độ đó — ví dụ ô giao giữa `date_key = 140101` và `product_sk = 32` chứa sẵn con số **`149.60`**, trả lời trực tiếp cho câu truy vấn ở góc trên bên trái (`WHERE date_key = 140101 AND product_sk = 32`).
- **Rút gọn chiều bằng tổng biên (`total`):** Dọc theo các hàng, dấu `+` cộng dồn `149.60 + 31.01 + 84.58 + 28.18 + ...` để điền vào cột **`total`** bên phải (`40710.53` cho ngày `140101`), trả lời tức thì cho câu truy vấn góc trên bên phải (`WHERE date_key = 140101`). Tương tự, cộng dồn dọc theo cột `32` (`149.60 + 132.18 + 196.75 + 178.36 + ...`) cho ra hàng **`total`** ở dưới cùng (`14967.09`), trả lời cho câu truy vấn góc dưới bên trái (`WHERE product_sk = 32`).
- Trong thực tế, một Star Schema ([[06 - OLTP vs OLAP and Data Warehousing]]) thường có từ 5 chiều trở lên (`date`, `product`, `store`, `promotion`, `customer`). Dù rất khó hình dung bằng mắt thường một khối **siêu lập phương 5 chiều (5-dimensional hypercube)**, nguyên lý toán học vẫn giữ nguyên: mỗi ô chứa doanh số của một tổ hợp 5 chiều `(date, product, store, promotion, customer)` cụ thể, và có thể cộng dồn liên tiếp dọc theo bất kỳ chiều nào.

---

## 3. Đánh đổi (Trade-offs) & Thực tế triển khai trong Data Warehouse

- **Ưu điểm vượt trội về tốc độ đọc:** Nhờ mọi tổ hợp tổng hợp đã được tính toán trước (*precomputed*), các truy vấn nằm trong phạm vi của cube đạt tốc độ gần như tức thì ($O(1)$). Chẳng hạn, nếu bạn muốn biết *"Tổng doanh thu của từng cửa hàng trong ngày hôm qua là bao nhiêu?"*, hệ thống chỉ cần nhìn thẳng vào các ô tổng dọc theo chiều `store` và `date` — hoàn toàn không cần quét qua hàng triệu dòng sự kiện gốc.

> [!warning] Nhược điểm chí mạng: Sự cứng nhắc của Data Cubes
> Đánh đổi lớn nhất của Data Cube là **bạn đánh mất hoàn toàn sự linh hoạt so với việc truy vấn trực tiếp trên dữ liệu thô**. Một Data Cube chỉ có thể trả lời các câu hỏi dựa trên những chiều (dimensions) đã được thiết kế và tính toán trước.
>
> **Ví dụ thực tế:** Nếu bạn muốn tính *"tỷ lệ phần trăm doanh thu đến từ các mặt hàng có giá bán lớn hơn $100"*, Data Cube ở trên **hoàn toàn bó tay** nếu thuộc tính `price` chưa từng được chọn làm một trục dimension của cube.

Chính vì sự cứng nhắc này, **hầu hết các Data Warehouse hiện đại đều cố gắng lưu giữ càng nhiều dữ liệu thô (raw data) càng tốt** (thường trên nền [[07 - Column-Oriented Storage and Compression|Column-Oriented Storage]]), và chỉ sử dụng các cấu trúc tổng hợp sẵn như Materialized Views hay Data Cubes như một **lớp tăng tốc hiệu năng (*performance boost*)** bổ trợ cho một số truy vấn hoặc dashboard cố định có tần suất chạy cực cao.
