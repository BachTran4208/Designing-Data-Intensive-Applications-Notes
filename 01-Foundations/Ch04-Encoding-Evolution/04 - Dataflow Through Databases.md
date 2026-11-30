---
tags:
  - ddia
  - dataflow
  - databases
  - schema-evolution
  - archival-storage
part: "Part I - Foundations of Data Systems"
chapter: "Ch04"
status: complete
aliases:
  - Dataflow Through Databases
  - Data Outlives Code
related:
  - "[[Ch04 - Encoding and Evolution]]"
  - "[[03 - Avro and The Merits of Schemas]]"
  - "[[06 - OLTP vs OLAP and Data Warehousing]]"
  - "[[Ch10 - Batch Processing]]"
---

# 04 - Dataflow Through Databases

> [!important] Core Principle (Nguyên lý cốt lõi)
> Trong một cơ sở dữ liệu, tiến trình ghi đóng vai trò mã hóa (*encoder*) và tiến trình đọc đóng vai trò giải mã (*decoder*). Ngay cả khi chỉ có một ứng dụng duy nhất truy cập DB, việc lưu dữ liệu xuống đĩa giống như **"gửi một thông điệp cho chính phiên bản tương lai của bạn"**. Quan trọng hơn, dữ liệu có vòng đời dài hơn mã nguồn rất nhiều (**Data outlives code**), khiến **Backward compatibility**, **Forward compatibility**, và việc **bảo toàn các trường chưa biết (unknown fields)** trở thành yêu cầu sống còn.

---

## 1. Bối cảnh & Bài toán: Hai chiều tương thích trong Database

Bất cứ khi nào bạn muốn truyền dữ liệu tới một tiến trình khác không dùng chung bộ nhớ, bạn phải encode nó thành chuỗi byte. Tính tương thích (compatibility) chính là mối quan hệ giữa tiến trình encode và tiến trình decode, thể hiện qua 3 luồng dữ liệu (*modes of dataflow*) chính: qua **Databases**, qua **Service calls (REST/RPC)**, và qua **Asynchronous message passing**.

Với **Database**:
- **Backward compatibility là hiển nhiên:** Nếu chỉ có một tiến trình đọc/ghi, phiên bản tương lai của chính tiến trình đó sẽ đọc lại dữ liệu do phiên bản quá khứ ghi ra — nếu không có backward compatibility, bạn không thể đọc được dữ liệu của chính mình.
- **Forward compatibility cũng thường xuyên bắt buộc:** Trong thực tế, hiếm khi chỉ có một instance duy nhất truy cập DB. Nhiều dịch vụ khác nhau hoặc nhiều instance của cùng một dịch vụ chạy song song để mở rộng tải và chịu lỗi. Khi bạn thực hiện **rolling upgrade**, một số instance đang chạy **code mới** trong khi các instance khác vẫn chạy **code cũ**. Một bản ghi có thể được **code mới ghi vào** và ngay sau đó bị **code cũ đọc ra** $\rightarrow$ đòi hỏi **Forward compatibility**.

---

## 2. Cái bẫy tinh vi: Mất dữ liệu khi Code cũ cập nhật bản ghi mới

Có một tình huống nguy hiểm thường bị bỏ qua khi code cũ và code mới cùng thao tác trên một database: giả sử phiên bản mới thêm trường `photoURL` vào schema `Person` và ghi một bản ghi có trường này vào DB. Ngay sau đó, một instance chạy **code cũ** (chưa hề biết tới sự tồn tại của `photoURL`) đọc bản ghi đó lên, cập nhật một trường khác (ví dụ `favoriteNumber`), rồi ghi ngược trở lại vào DB.

Hành vi mong muốn là code cũ phải **giữ nguyên vẹn trường `photoURL`** mặc dù nó không hiểu trường đó. Dù các định dạng encoding (như JSON, Protobuf, Thrift) đều hỗ trợ bỏ qua và giữ lại các trường lạ ở tầng định dạng, **lỗi lại thường xảy ra ở tầng code ứng dụng** khi bạn chuyển đổi qua lại với các *model objects*, như minh họa chi tiết ở Figure 4-7:

![[fig-4-07.png]]
*Figure 4-7: Khi một phiên bản cũ của ứng dụng cập nhật dữ liệu được ghi bởi phiên bản mới, dữ liệu có thể bị mất nếu không cẩn thận.*

**Giải thích từng bước theo Figure 4-7:**
1. **Góc dưới bên trái (DB):** Phiên bản code mới đã ghi vào DB một bản ghi JSON đầy đủ 4 trường: `{"userName": "Martin", "favoriteNumber": 1337, "interests": ["hacking"], "photoURL": "http://..."}`.
2. **Bước đọc và giải mã (`Read and decode into model object`):** Một instance chạy **code cũ** đọc JSON này và parse vào class Java `Person` cũ — class này chỉ khai báo đúng 3 thuộc tính `userName`, `favoriteNumber`, `interests` (hoàn toàn không biết tới `photoURL`). Trong quá trình ánh xạ vào model object, trường `photoURL` bị âm thầm vứt bỏ.
3. **Bước cập nhật và ghi đè (`Update, reencode and write back`):** Code cũ gọi `person.setFavoriteNumber(42)` rồi gọi `db.write(person.toJSON())`.
4. **Góc dưới bên phải (DB):** Kết quả ghi xuống DB chỉ còn `{"userName": "Martin", "favoriteNumber": 42, "interests": ["hacking"]}` — **giá trị của trường `photoURL` đã bị xóa mất vĩnh viễn**! Giải quyết lỗi này không khó (chỉ cần giữ lại các trường chưa biết trong một map phụ của model object hoặc dùng partial update), nhưng lập trình viên bắt buộc phải nhận thức được nó.

---

## 3. Data Outlives Code & Tiến hóa Schema trên Dữ liệu Lịch sử

Một cơ sở dữ liệu cho phép cập nhật bất kỳ bản ghi nào vào bất kỳ lúc nào. Điều này dẫn đến một thực tế thú vị: bên trong cùng một cơ sở dữ liệu, bạn có thể có những bản ghi vừa được ghi **5 mili-giây trước**, nằm chung với những bản ghi đã được ghi từ **5 năm trước**.

Khi bạn deploy phiên bản ứng dụng mới lên server, toàn bộ mã nguồn cũ có thể bị thay thế sạch sẽ chỉ trong vài phút. Nhưng dữ liệu trong DB thì không như vậy: dữ liệu 5 năm tuổi vẫn nằm nguyên trên đĩa với định dạng encoding nguyên thủy của nó, trừ phi bạn chủ động chạy script viết lại (*migrate*) toàn bộ. Hiện tượng này được đúc kết thành câu châm ngôn nổi tiếng: **"Data outlives code"** (*Dữ liệu sống lâu hơn mã nguồn*).

- **Tránh viết lại toàn bộ dữ liệu:** Việc migrate dữ liệu cũ sang schema mới trên một tập dữ liệu khổng lồ là cực kỳ tốn kém và rủi ro, nên hầu hết các database đều tìm cách né tránh.
- **Cách RDBMS & Document DB xử lý:** Hầu hết các cơ sở dữ liệu quan hệ cho phép thực hiện các thay đổi schema đơn giản — chẳng hạn `ALTER TABLE ... ADD COLUMN` với giá trị mặc định `NULL` — **mà không cần viết lại các dòng cũ trên đĩa** *(ngoại trừ MySQL thường copy và viết lại toàn bộ bảng dù không thực sự cần thiết)*. Khi đọc một dòng cũ, database tự động điền `NULL` cho các cột còn thiếu trên đĩa. Tương tự, hệ thống document store **Espresso** của LinkedIn sử dụng **Avro** làm định dạng lưu trữ để tận dụng các quy tắc schema evolution. Nhờ vậy, toàn bộ DB trông như thể được mã hóa bằng một schema thống nhất dù bên dưới đĩa chứa đủ mọi phiên bản lịch sử.

---

## 4. Lưu trữ Lưu trữ Dài hạn (Archival Storage)

Định kỳ, bạn có thể chụp một bản **snapshot** của toàn bộ database để sao lưu (*backup*) hoặc nạp vào **Data Warehouse** ([[06 - OLTP vs OLAP and Data Warehousing]]). Trong trường hợp này, bản **data dump** thường được mã hóa đồng nhất bằng **phiên bản schema mới nhất** — dù dữ liệu gốc trong database nguồn là sự pha trộn của nhiều phiên bản schema từ nhiều thời kỳ khác nhau. Vì đằng nào bạn cũng phải sao chép toàn bộ dữ liệu, việc chuẩn hóa bản sao sang một schema duy nhất là hoàn toàn hợp lý.

Do file data dump được ghi một lần duy nhất và sau đó hoàn toàn **bất biến (immutable)**, các định dạng như **Avro object container files** là lựa chọn cực kỳ phù hợp. Đây cũng là cơ hội lý tưởng để chuyển đổi dữ liệu sang định dạng lưu trữ theo cột phục vụ phân tích như **Parquet** ([[07 - Column-Oriented Storage and Compression]] và [[Ch10 - Batch Processing]]).
