---
tags:
  - ddia
  - olap
  - columnar-storage
  - compression
  - vectorized-processing
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - Column-Oriented Storage
  - Bitmap Encoding
  - Run-Length Encoding
  - Vectorized Processing
related:
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[06 - OLTP vs OLAP and Data Warehousing]]"
  - "[[08 - Materialized Views and Data Cubes]]"
  - "[[02 - SSTables and LSM-Trees]]"
---

# 07 - Column-Oriented Storage and Compression

> [!important] Core Principle (Nguyên lý cốt lõi)
> Khi bảng sự kiện (*fact table*) phình tới hàng nghìn tỷ dòng và hàng trăm cột, việc lưu trữ theo dòng (*row-oriented*) khiến mọi truy vấn phân tích phải đọc hàng trăm cột thừa thải từ đĩa. **Column-Oriented Storage** đảo ngược cách bố trí vật lý: lưu toàn bộ giá trị của **từng cột** vào các file riêng biệt. Kết hợp với **Bitmap / Run-Length Encoding (RLE)**, **Vectorized Processing** trong CPU L1 cache, và **Sort Order**, kiến trúc này giảm hàng chục lần lượng I/O và bứt phá tốc độ xử lý phân tích.

---

## 1. Bối cảnh & Bài toán: Nghịch lý của bảng Fact siêu rộng

Nếu bạn có hàng nghìn tỷ dòng và hàng petabyte dữ liệu trong bảng `fact_sales` (thường rộng **hơn 100 cột**), một truy vấn phân tích điển hình thực chất chỉ chạm tới **4 hoặc 5 cột** cùng lúc (`SELECT *` hầu như không bao giờ được dùng trong analytics). Xét ví dụ truy vấn phân tích thói quen mua trái cây tươi và kẹo theo ngày trong tuần (Example 3-1 trong sách):

```sql
SELECT
  dim_date.weekday, dim_product.category,
  SUM(fact_sales.quantity) AS quantity_sold
FROM fact_sales
  JOIN dim_date    ON fact_sales.date_key   = dim_date.date_key
  JOIN dim_product ON fact_sales.product_sk = dim_product.product_sk
WHERE
  dim_date.year = 2013 AND
  dim_product.category IN ('Fresh fruit', 'Candy')
GROUP BY
  dim_date.weekday, dim_product.category;
```

Truy vấn này quét qua một lượng dòng khổng lồ (mọi giao dịch mua trái cây hoặc kẹo trong năm 2013), nhưng trên bảng `fact_sales`, nó chỉ cần đọc đúng **3 cột**: `date_key`, `product_sk` và `quantity`, bỏ qua hơn 95 cột còn lại.

- **Sự bất lực của Row-Oriented Storage:** Trong hầu hết các OLTP databases, dữ liệu được lưu theo hàng (*row-oriented*): toàn bộ các giá trị của một dòng được đặt cạnh nhau thành một khối byte liên tiếp (tương tự ở document database). Ngay cả khi bạn có index trên `date_key` và `product_sk` để định vị các dòng phù hợp, storage engine theo dòng vẫn buộc phải **nạp toàn bộ từng dòng (gồm hơn 100 thuộc tính) từ đĩa vào RAM**, giải mã chúng rồi mới lọc bỏ những dòng/cột không cần thiết. Quá trình này cực kỳ chậm và lãng phí băng thông đĩa.
- **Giải pháp Column-Oriented Storage:** Ý tưởng rất trực diện: thay vì gom các giá trị của cùng một *dòng* lại với nhau, hãy **gom toàn bộ các giá trị của cùng một *cột* lại với nhau** vào một file riêng biệt (như **Parquet** — định dạng cột hỗ trợ cả mô hình document dựa trên Google Dremel, **ORC**, hay **Vertica**). Khi đó, truy vấn ở trên chỉ cần đọc và giải mã đúng 3 file cột cần thiết. Để khi cần có thể tái tạo lại một dòng hoàn chỉnh, kiến trúc cột dựa trên một quy ước bất di bất dịch: **tất cả các file cột phải lưu các dòng theo cùng một thứ tự** — do đó để ghép lại dòng thứ 23 của bảng, engine chỉ cần lấy phần tử thứ 23 ở mỗi file cột ghép lại với nhau.

Sự chuyển đổi cách bố trí dữ liệu từ bảng quan hệ sang các file cột độc lập được minh họa trực quan trong Figure 3-10:

![[fig-3-10.png]]
*Figure 3-10: Lưu trữ dữ liệu quan hệ theo cột, thay vì theo hàng.*

**Giải thích từng bước theo Figure 3-10:**
- Ở nửa trên là bảng `fact_sales table` gồm 8 dòng dữ liệu với 8 cột (`date_key`, `product_sk`, `store_sk`, `promotion_sk`, `customer_sk`, `quantity`, `net_price`, `discount_price`).
- Ở nửa dưới là **Columnar storage layout**, nơi mỗi cột được tách thành một chuỗi dữ liệu riêng biệt: `date_key file contents` lưu liên tiếp `140102, 140102, 140102, 140102, 140103, 140103, 140103, 140103`; `product_sk file contents` lưu `69, 69, 69, 74, 31, 31, 31, 31`; `store_sk file contents` lưu `4, 5, 5, 3, 2, 3, 3, 8`... Để tái tạo lại dòng đầu tiên của `fact_sales`, engine chỉ cần ghép phần tử thứ nhất của cả 8 file lại (`140102 | 69 | 4 | NULL | NULL | 1 | 13.99 | 13.99`). Còn khi chạy truy vấn Example 3-1, engine chỉ cần mở đúng 3 file `date_key`, `product_sk` và `quantity`.

*(Lưu ý dễ nhầm lẫn: **Cassandra** và **HBase** có khái niệm "column families" kế thừa từ Bigtable, nhưng gọi chúng là column-oriented là rất sai lệch: bên trong mỗi column family, chúng vẫn lưu toàn bộ các cột của một dòng nằm cạnh nhau cùng với row key và không áp dụng column compression).*

---

## 2. Cơ chế nén cột: Bitmap Encoding, RLE & Vectorized Processing

Ngoài việc chỉ đọc đúng các cột cần thiết, ta có thể giảm áp lực lên băng thông đĩa sâu hơn nữa bằng cách nén dữ liệu. Dữ liệu dọc theo một cột thường có tính lặp lại rất cao, tạo điều kiện lý tưởng cho các thuật toán nén — đặc biệt là **bitmap encoding**.

### Bitmap Encoding & Run-Length Encoding (RLE)
Thông thường, số lượng giá trị phân biệt ($n$) trong một cột là rất nhỏ so với tổng số dòng của bảng (ví dụ: một nhà bán lẻ có hàng tỷ giao dịch bán hàng, nhưng chỉ có khoảng 100.000 mã sản phẩm phân biệt `product_sk`, hoặc cột `country` chỉ có khoảng 200 giá trị). Ta biến một cột có $n$ giá trị phân biệt thành **$n$ bitmap riêng lẻ**: mỗi bitmap ứng với một giá trị, gồm 1 bit cho mỗi dòng (`1` nếu dòng đó mang giá trị đó, `0` nếu không).

- Nếu $n$ rất nhỏ (như cột `country`), có thể lưu thẳng mỗi bitmap dưới dạng 1 bit/dòng.
- Nhưng nếu $n$ lớn hơn (như 100.000 sản phẩm), phần lớn các bitmap sẽ chứa dày đặc các số `0` (gọi là *sparse bitmaps*). Lúc này, mỗi bitmap được nén tiếp bằng **Run-Length Encoding (RLE)** — chỉ lưu số lượng bit `0` và `1` lặp liên tiếp nhau, giúp kích thước lưu trữ thu gọn xuống mức đáng kinh ngạc.

Hãy theo dõi quá trình mã hóa một cột thành các bitmap rồi nén RLE trên ví dụ thực tế trong Figure 3-11:

![[fig-3-11.png]]
*Figure 3-11: Lưu trữ nén và đánh chỉ mục bitmap cho một cột duy nhất (`product_sk`).*

**Giải thích từng bước theo Figure 3-11:**
- Ở trên cùng là 18 giá trị thô của cột `product_sk`: `69, 69, 69, 69, 74, 31, 31, 31, 31, 29, 30, 30, 31, 31, 31, 68, 69, 69`.
- Ở giữa (**Bitmap for each possible value**), cột này được tách thành 6 bitmap tương ứng với 6 giá trị phân biệt (`29`, `30`, `31`, `68`, `69`, `74`). Ví dụ ở hàng `product_sk = 69`, 4 bit đầu là `1` (ứng với 4 giá trị `69` đầu tiên), tiếp theo là 12 bit `0`, rồi 2 bit `1` ở cuối.
- Ở dưới cùng (**Run-length encoding**), các bitmap thưa được nén cực gọn thành các cặp đếm số lần lặp liên tiếp: `product_sk = 29` chỉ còn `9, 1` (*9 số 0, 1 số 1, phần còn lại toàn 0*); `product_sk = 31` còn `5, 4, 3, 3` (*5 số 0, 4 số 1, 3 số 0, 3 số 1*); `product_sk = 69` còn `0, 4, 12, 2` (*0 số 0, 4 số 1, 12 số 0, 2 số 1*).

### Thực thi truy vấn Bitwise & Vectorized Processing
Cấu trúc bitmap đặc biệt phù hợp với các điều kiện lọc `WHERE` trong Data Warehouse:
- `WHERE product_sk IN (30, 68, 69)`: Engine nạp 3 bitmap tương ứng với `product_sk = 30`, `68`, `69` rồi tính phép **Bitwise OR** giữa ba bitmap đó cực kỳ nhanh.
- `WHERE product_sk = 31 AND store_sk = 3`: Engine nạp bitmap của `product_sk = 31` và bitmap của `store_sk = 3` rồi tính phép **Bitwise AND**. Phép toán này chính xác tuyệt đối bởi vì mọi cột đều giữ nguyên thứ tự dòng: bit thứ $k$ trong bitmap cột này tương ứng với chính xác cùng một dòng với bit thứ $k$ trong bitmap cột kia.

**Tối ưu băng thông RAM-tới-CPU (Vectorized Processing):**
Với các truy vấn quét hàng triệu dòng, nút thắt không chỉ nằm ở đường truyền từ đĩa vào RAM, mà còn nằm ở **băng thông từ RAM vào CPU cache**, các lỗi dự đoán rẽ nhánh (*branch mispredictions*), sự gián đoạn đường ống lệnh (*CPU pipeline bubbles*), và khả năng tận dụng tập lệnh **SIMD** (*single-instruction-multi-data*).

Bố trí theo cột giúp giải quyết triệt để bài toán CPU này: query engine có thể nạp một khối dữ liệu cột đã nén vừa khít vào **CPU L1 cache** (nhờ nén nên chứa được nhiều dòng hơn hẳn trong cùng một dung lượng L1 cache) và duyệt qua nó bằng một vòng lặp chặt (*tight loop*, hoàn toàn không có lời gọi hàm phức tạp). Các toán tử như `Bitwise AND` và `OR` được thiết kế để chạy trực tiếp trên các khối dữ liệu đang nén đó — kỹ thuật này được gọi là **vectorized processing**.

---

## 3. Sort Order trong Column Storage & Đa thứ tự sắp xếp (C-Store / Vertica)

Trong một column store, thứ tự các dòng ban đầu không bắt buộc (dễ nhất là lưu theo thứ tự chèn vào để chỉ cần nối thêm vào cuối mỗi file cột). Tuy nhiên, giống như ý tưởng của [[02 - SSTables and LSM-Trees|SSTables]], ta có thể chủ động áp đặt một thứ tự sắp xếp (*sort order*) để biến nó thành một cơ chế đánh chỉ mục cực mạnh.

- **Nguyên tắc tối quan trọng:** Tuyệt đối **không được sắp xếp từng cột một cách độc lập**, vì làm vậy sẽ phá hủy mối liên kết giữa phần tử thứ $k$ của các cột và khiến bạn không bao giờ tái tạo lại được dòng ban đầu. Thay vào đó, dữ liệu phải được **sắp xếp theo toàn bộ từng dòng**, dựa trên các cột ưu tiên do DBA lựa chọn theo mẫu truy vấn phổ biến. Ví dụ: chọn `date_key` làm **sort key 1** (để các truy vấn tháng gần nhất chỉ cần quét phần đuôi bảng) và `product_sk` làm **sort key 2** (để mọi giao dịch của cùng một sản phẩm trong cùng một ngày nằm gom lại cạnh nhau).
- **Tác dụng cộng hưởng với nén RLE:** Nếu cột `sort key 1` không có quá nhiều giá trị phân biệt, sau khi sắp xếp nó sẽ tạo thành những chuỗi dài liên tiếp các giá trị giống hệt nhau. Một thuật toán RLE đơn giản có thể nén cột đó xuống **chỉ còn vài kilobyte ngay cả khi bảng có hàng tỷ dòng**. Hiệu ứng nén này mạnh nhất ở sort key 1, giảm dần ở sort key 2, 3 (vì bị xáo trộn theo các key trước), và các cột phía sau gần như ngẫu nhiên.
- **Lưu nhiều Sort Orders khác nhau (C-Store & Vertica):** Vì các truy vấn khác nhau hưởng lợi từ các thứ tự sắp xếp khác nhau, hệ thống **C-Store** (và phiên bản thương mại **Vertica**) đưa ra một ý tưởng thông minh: dữ liệu vốn dĩ đã phải sao chép (**replicate**) sang nhiều máy để tránh mất dữ liệu khi hỏng phần cứng. Thay vì lưu các bản sao giống hệt nhau, **hãy lưu mỗi bản sao theo một sort order khác nhau**! Khi có truy vấn tới, engine sẽ chọn bản sao có thứ tự sắp xếp khớp nhất để xử lý. *(Khác với việc tạo nhiều secondary index trong row-store vốn lưu con trỏ trỏ về dữ liệu gốc ở heap/clustered index, trong column store không hề có con trỏ mà mỗi bản sao chỉ chứa các cột giá trị thuần túy).*

---

## 4. Ghi dữ liệu vào Column-Oriented Storage (LSM-to-Column)

> [!warning] Điểm gãy của Update-in-place trên Column Storage
> Mọi tối ưu hóa trên (tách cột, nén Bitmap/RLE, sắp xếp theo sort order) giúp tăng tốc độ đọc phân tích lên gấp bội, nhưng lại khiến **thao tác ghi trở nên cực kỳ khó khăn**. Một cách tiếp cận ghi đè tại chỗ (*update-in-place*) kiểu [[03 - B-Trees and Write-Ahead Log|B-Tree]] là **hoàn toàn bất khả thi** trên các cột đã nén: nếu bạn muốn chèn một dòng vào giữa một bảng đã sắp xếp, bạn gần như phải giải nén và viết lại toàn bộ tất cả các file cột trên đĩa để giữ đồng bộ vị trí dòng $k$ trên mọi cột.

```mermaid
flowchart LR
    W["Incoming Writes<br/>(Insert / Update / Delete)"] --> Mem["In-Memory Store<br/>(Sorted, Row hoặc Column)"]
    Mem -->|"Khi tích lũy đủ lớn"| Merge["Bulk Merge & Compress<br/>(Sort Order + Bitmap/RLE)"]
    Disk[("On-Disk Column Files<br/>(Immutable, Compressed)")] --> Merge
    Merge -->|"Ghi ra các file cột mới"| Disk

    Q["Analyst Query"] --> Opt["Query Optimizer<br/>(Tự động gộp kết quả)"]
    Mem --> Opt
    Disk --> Opt
```

**Giải pháp (mượn từ [[02 - SSTables and LSM-Trees|LSM-Trees]] — cách Vertica vận hành):**
Tất cả các lệnh ghi đầu tiên đều đi vào một **in-memory store** (không quan trọng bên trong RAM là row-oriented hay column-oriented), nơi chúng được sắp xếp và chuẩn bị sẵn sàng. Khi lượng ghi tích lũy đủ lớn, chúng được **gộp theo lô (bulk merge)** với các file cột trên đĩa và ghi ra các file cột mới hoàn chỉnh. Về phía đọc, **query optimizer** sẽ âm thầm kiểm tra cả dữ liệu cột trên đĩa lẫn các bản ghi mới trong RAM rồi gộp kết quả lại — nhờ đó nhà phân tích nhìn thấy ngay lập tức dữ liệu vừa được chèn/sửa/xóa mà không hề hay biết sự phức tạp bên dưới.
