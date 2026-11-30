---
tags:
  - ddia
  - encoding
  - evolution
  - avro
  - schema-registry
part: "Part I - Foundations of Data Systems"
chapter: "Ch04"
status: complete
aliases:
  - Apache Avro
  - Writer Schema
  - Reader Schema
  - Merits of Schemas
related:
  - "[[Ch04 - Encoding and Evolution]]"
  - "[[01 - Formats for Encoding Data (Language-Specific, JSON, XML, Binary)]]"
  - "[[02 - Thrift and Protocol Buffers]]"
  - "[[Ch10 - Batch Processing]]"
---

# 03 - Avro and The Merits of Schemas

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Apache Avro** (khởi nguồn năm 2009 như một dự án con của Hadoop) đi xa hơn Thrift và Protobuf một bước: **loại bỏ cả field tags lẫn type annotations** khỏi chuỗi byte nhị phân, đạt kích thước nén nhỏ nhất (**32 bytes**). Để làm được điều này mà vẫn tiến hóa schema linh hoạt, Avro tách biệt **Writer's Schema** và **Reader's Schema**, đồng thời đối chiếu tên trường để tự động dịch dữ liệu khi đọc — khiến Avro đặc biệt thân thiện với **dynamically generated schemas**.

---

## 1. Bối cảnh & Định nghĩa Schema của Avro

Avro ra đời khi các kỹ sư Hadoop nhận thấy Thrift không phù hợp với các bài toán xử lý dữ liệu lô quy mô lớn ([[Ch10 - Batch Processing]]). Avro cung cấp hai ngôn ngữ định nghĩa schema: **Avro IDL** (thân thiện cho con người chỉnh sửa) và **JSON representation** (dễ dàng cho máy móc đọc và sinh tự động).

**Bản ghi `Person` viết bằng Avro IDL:**
```avro
record Person {
    string               userName;
    union { null, long } favoriteNumber = null;
    array<string>        interests;
}
```

**Bản tương đương bằng JSON:**
```json
{
    "type": "record",
    "name": "Person",
    "fields": [
        {"name": "userName",       "type": "string"},
        {"name": "favoriteNumber", "type": ["null", "long"], "default": null},
        {"name": "interests",      "type": {"type": "array", "items": "string"}}
    ]
}
```

Điều đập vào mắt đầu tiên là **hoàn toàn không có tag numbers** (`1`, `2`, `3`) trong schema của Avro.

---

## 2. Cơ chế hoạt động chi tiết (Under the Hood): Chuỗi Byte 32 Bytes

Khi mã hóa bản ghi mẫu Example 4-1 bằng schema trên, Avro chỉ tốn đúng **32 bytes** — nhỏ gọn nhất trong tất cả các định dạng được xét ở Chương 4 (Figure 4-5):

![[fig-4-05.png]]
*Figure 4-5: Bản ghi mẫu được mã hóa bằng Avro (32 bytes).*

**Giải thích từng bước theo Figure 4-5:**
- Nhìn vào chuỗi byte, ta thấy **không hề có bất kỳ thông tin nào để nhận diện trường hay kiểu dữ liệu** — chuỗi byte đơn thuần là các giá trị nối đuôi nhau liên tiếp:
  - `0c` (giá trị `6` mã hóa dạng varint có bit dấu) báo chuỗi dài 6 bytes, theo sau là `"Martin"` (`4d 61 72 74 69 6e`). Không có byte nào nói đây là kiểu `string` hay trường `userName`.
  - `02` (`00000010`) báo hiệu chọn nhánh `1` của kiểu union (`long`, không phải `null`), theo sau là số `1337` mã hóa varint 2 byte **`f2 14`** (giống Thrift CompactProtocol).
  - `04` báo hiệu có **2 phần tử mảng** theo sau: chuỗi dài 11 (`16`) `"daydreaming"`, chuỗi dài 7 (`0e`) `"hacking"`, và kết thúc mảng bằng byte `00` (`end of array`).
- Để parse được chuỗi byte trần trụi này, bộ giải mã bắt buộc phải đi qua các trường **theo đúng thứ tự xuất hiện trong schema** và dùng chính schema để biết kiểu dữ liệu của từng phần. Nếu reader dùng sai schema so với writer, dữ liệu giải mã ra sẽ sai lệch hoàn toàn.

---

## 3. Writer's Schema vs. Reader's Schema & Quy tắc Schema Evolution

Vậy Avro hỗ trợ tiến hóa schema như thế nào khi trong chuỗi byte không có field tag? Bí quyết nằm ở cặp khái niệm **Writer's Schema** và **Reader's Schema**:
- **Writer's schema:** Phiên bản schema mà ứng dụng ghi dùng để encode dữ liệu (thường được biên dịch sẵn vào ứng dụng ghi).
- **Reader's schema:** Phiên bản schema mà ứng dụng đọc kỳ vọng nhận được (dùng để sinh code hoặc đọc dữ liệu).

**Ý tưởng đột phá:** Trong Avro, writer's schema và reader's schema **không cần phải giống hệt nhau — chúng chỉ cần tương thích (compatible)**. Khi đọc dữ liệu, thư viện Avro đặt hai schema cạnh nhau và tự động dịch dữ liệu từ writer's schema sang reader's schema (Figure 4-6):

![[fig-4-06.png]]
*Figure 4-6: Trình đọc Avro tự động giải quyết sự khác biệt giữa writer's schema và reader's schema.*

**Giải thích từng bước theo Figure 4-6:**
- Thư viện Avro đối chiếu các trường giữa hai schema **dựa theo tên trường (`Field name`)**, nên việc thứ tự các trường bị thay đổi hoàn toàn không thành vấn đề (như `userName` và `interests` nằm ở vị trí khác nhau giữa hai bảng nhưng vẫn được mũi tên nối khớp chính xác).
- Trường `photoURL` có mặt trong *Writer's schema* nhưng không có trong *Reader's schema* $\rightarrow$ reader tự động **bỏ qua (ignore)** giá trị đó.
- Trường `userID` (`long`) được *Reader's schema* kỳ vọng nhưng không tồn tại trong *Writer's schema* $\rightarrow$ reader tự động điền **giá trị mặc định (default value)** được khai báo trong reader's schema.
- Trường `favoriteNumber` có kiểu `union {null, long}` ở writer và `union {null, int}` ở reader $\rightarrow$ thư viện Avro tự động chuyển đổi kiểu nếu tương thích.

### Quy tắc Schema Evolution trong Avro
- **Thêm hoặc xóa trường:** Để giữ tương thích cả hai chiều (*forward* và *backward*), bạn **chỉ được phép thêm hoặc xóa một trường có khai báo `default value`**. Nếu thêm trường *không có* default value, reader mới đọc dữ liệu cũ sẽ lỗi (phá *backward compatibility*). Nếu xóa trường *không có* default value, reader cũ đọc dữ liệu mới sẽ lỗi (phá *forward compatibility*).
- **Kiểu `union` cho giá trị `null`:** Khác với nhiều ngôn ngữ mặc định cho phép mọi biến đều nhận `null`, Avro bắt buộc phải khai báo tường minh bằng kiểu **union** (ví dụ `union { null, long, string }`) nếu muốn một trường có thể nhận `null`, và giá trị mặc định `null` chỉ dùng được khi `null` nằm trong union đó (cụ thể là nhánh đầu tiên của union). Điều này hơi dài dòng nhưng giúp ngăn chặn nhiều lỗi `NullPointerException` ngớ ngẩn.
- **Đổi tên trường & Thêm nhánh Union:** Có thể đổi tên trường bằng cách khai báo **`aliases`** trong reader's schema để khớp với tên cũ ở writer's schema (tính năng này *backward compatible* nhưng *không forward compatible*). Tương tự, thêm một nhánh mới vào kiểu union cũng chỉ *backward compatible* mà không *forward compatible*.

---

## 4. Làm sao Reader biết được Writer's Schema? & Dynamically Generated Schemas

Vì không thể nhúng toàn bộ schema vào từng bản ghi nhỏ (sẽ làm kích thước phình to phản tác dụng), Avro truyền thông tin writer's schema tùy theo ngữ cảnh sử dụng:
1. **File lớn chứa hàng triệu bản ghi (như trong Hadoop):** Ghi writer's schema **đúng một lần ở phần header đầu file** (*Avro object container files*).
2. **Cơ sở dữ liệu có các bản ghi được ghi ở nhiều thời điểm khác nhau:** Mỗi bản ghi bắt đầu bằng một **version number** (hoặc mã hash của schema), và database lưu một bảng ánh xạ các schema versions (ví dụ hệ thống **Espresso** của LinkedIn hoạt động theo cách này).
3. **Kết nối mạng hai chiều (Avro RPC):** Hai tiến trình thương lượng phiên bản schema ngay khi thiết lập kết nối và dùng suốt vòng đời kết nối đó.

### Lợi thế lớn: Dynamically Generated Schemas & Ngôn ngữ kiểu động
Tại sao việc **không có field tag** lại quan trọng? Giả sử bạn cần dump toàn bộ nội dung một cơ sở dữ liệu quan hệ ra file nhị phân để tránh các lỗi của JSON/CSV/SQL. Với Avro, bạn có thể viết script **tự động sinh ra Avro schema (dạng JSON)** từ schema của bảng SQL (mỗi cột thành một trường mang đúng tên cột) và dump dữ liệu ra file container. Khi bảng SQL thêm hoặc bớt cột, tiến trình export chỉ việc sinh lại Avro schema mới mà không cần ai can thiệp; vì Avro khớp trường theo tên, reader cũ vẫn đọc được file mới trơn tru. Nếu dùng Thrift hay Protobuf, mỗi lần bảng SQL đổi cột, quản trị viên phải gán tay lại *field tag* và hết sức cẩn thận để không trùng tag cũ đã xóa.

Ngoài ra, khác với Thrift/Protobuf **bắt buộc phải chạy code generation** (rất hữu ích cho ngôn ngữ kiểu tĩnh như Java/C++/C# để kiểm tra kiểu lúc biên dịch và autocomplete IDE, nhưng lại là rào cản phiền phức cho ngôn ngữ kiểu động như Python, Ruby, JavaScript), Avro cho phép dùng **tùy chọn** code generation hoặc **không cần code generation**: bạn chỉ việc mở một Avro object container file (vốn tự mô tả — *self-describing* vì đã nhúng writer's schema ở đầu file) và phân tích dữ liệu trực tiếp giống như đọc file JSON — cực kỳ hợp với các ngôn ngữ xử lý dữ liệu động như **Apache Pig**.

---

## 5. Giá trị cốt lõi của các Định dạng dùng Schema (The Merits of Schemas)

Mặc dù các ngôn ngữ schema của Protobuf, Thrift và Avro đơn giản hơn nhiều so với XML Schema hay JSON Schema (vốn hỗ trợ kiểm tra regex phức tạp hay miền giá trị `0..100`), chúng kế thừa tư tưởng vững chắc từ chuẩn **ASN.1** (năm 1984, hiện vẫn dùng mã hóa chứng chỉ SSL X.509) và mang lại **4 lợi ích vượt trội** so với JSON/XML/CSV:

1. **Siêu nhỏ gọn:** Tiết kiệm dung lượng lưu trữ và băng thông mạng vượt bậc nhờ loại bỏ hoàn toàn tên trường khỏi dữ liệu.
2. **Tài liệu sống luôn cập nhật (Up-to-date Documentation):** Vì schema là thành phần bắt buộc để giải mã dữ liệu, bạn luôn chắc chắn 100% tài liệu schema khớp với thực tế (trong khi tài liệu viết tay rất nhanh bị lỗi thời).
3. **Kiểm tra tương thích tự động trước khi deploy:** Lưu trữ các phiên bản schema trong một Schema Registry cho phép kiểm tra tự động tính *forward* và *backward compatibility* ngay ở bước build/CI trước khi bất kỳ dòng code nào được triển khai.
4. **Code generation & Type safety:** Sinh code tự động cho các ngôn ngữ kiểu tĩnh giúp phát hiện lỗi kiểu dữ liệu ngay tại thời điểm biên dịch (*compile time*).

Tóm lại, tiến hóa schema (*schema evolution*) mang lại sự linh hoạt tương đương mô hình *schemaless / schema-on-read* của JSON ([[Ch02 - Data Models and Query Languages]]), nhưng đi kèm bộ công cụ tốt hơn và những cam kết an toàn chặt chẽ hơn nhiều cho dữ liệu.
