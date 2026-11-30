---
tags:
  - ddia
  - encoding
  - evolution
  - json
  - xml
  - messagepack
part: "Part I - Foundations of Data Systems"
chapter: "Ch04"
status: complete
aliases:
  - Encoding Formats
  - Backward Compatibility
  - Forward Compatibility
  - MessagePack
related:
  - "[[Ch04 - Encoding and Evolution]]"
  - "[[02 - Thrift and Protocol Buffers]]"
  - "[[03 - Avro and The Merits of Schemas]]"
  - "[[Ch01 - Reliable, Scalable, Maintainable]]"
  - "[[Ch02 - Data Models and Query Languages]]"
---

# 01 - Formats for Encoding Data (Language-Specific, JSON, XML, Binary)

> [!important] Core Principle (Nguyên lý cốt lõi)
> Ứng dụng luôn thay đổi theo thời gian (*Evolvability* — [[Ch01 - Reliable, Scalable, Maintainable]]). Trong các hệ thống lớn, việc nâng cấp diễn ra theo kiểu **rolling upgrade** (triển khai dần từng node) hoặc phụ thuộc vào người dùng cập nhật app trên thiết bị, khiến **code cũ, code mới, dữ liệu cũ và dữ liệu mới cùng tồn tại song song**. Do đó, mọi định dạng mã hóa dữ liệu (*encoding*) đều phải đảm bảo cả **Backward compatibility** (code mới đọc được dữ liệu cũ) lẫn **Forward compatibility** (code cũ đọc được dữ liệu mới mà không bị sập).

---

## 1. Bối cảnh & Bài toán: Rolling Upgrades và Hai chiều Tương thích

Trong một ứng dụng quy mô lớn, khi bạn thay đổi schema hoặc thêm một trường dữ liệu mới, mã nguồn không thể được cập nhật đồng loạt trong một tích tắc trên toàn hệ thống:
- **Ở phía server:** Bạn thường thực hiện **rolling upgrade** (hay *staged rollout*) — triển khai phiên bản mới lên vài node trước, kiểm tra xem nó có chạy ổn định không rồi mới cuốn chiếu sang các node còn lại. Cách này giúp nâng cấp không gây downtime và khuyến khích phát hành thường xuyên hơn.
- **Ở phía client:** Bạn hoàn toàn phụ thuộc vào người dùng cuối, những người có thể mất hàng tháng trời mới bấm nút cập nhật ứng dụng di động.

Hệ quả tất yếu là các phiên bản code cũ/mới và định dạng dữ liệu cũ/mới sẽ **cùng tồn tại đồng thời**. Để hệ thống không gãy, ta cần duy trì tính tương thích theo cả hai chiều:
1. **Backward compatibility (Tương thích ngược):** Code *mới* có thể đọc dữ liệu do code *cũ* ghi ra. Chiều này thường không quá khó: tác giả của code mới biết rõ định dạng cũ và có thể chủ động xử lý (thậm chí giữ lại nhánh code cũ để đọc dữ liệu cũ).
2. **Forward compatibility (Tương thích xuôi):** Code *cũ* có thể đọc dữ liệu do code *mới* ghi ra. Chiều này tinh tế và khó hơn, vì nó đòi hỏi code cũ phải biết cách **bỏ qua một cách an toàn** những phần bổ sung mà phiên bản code mới thêm vào sau này.

### Hai biểu diễn dữ liệu của một chương trình
Mọi chương trình thường làm việc với dữ liệu ở ít nhất hai dạng biểu diễn:
1. **Trong RAM (In-memory):** Dữ liệu nằm trong objects, structs, lists, arrays, hash tables, trees — được tối ưu cho CPU thao tác nhanh thông qua **con trỏ (pointers)**.
2. **Trên đĩa hoặc qua mạng:** Khi muốn ghi dữ liệu ra file hoặc gửi qua mạng tới tiến trình khác, con trỏ bộ nhớ hoàn toàn vô nghĩa với tiến trình khác. Do đó ta phải chuyển dữ liệu thành một **chuỗi byte tự chứa (self-contained sequence of bytes)** (ví dụ một tài liệu JSON).

Quá trình dịch từ biểu diễn trong RAM sang chuỗi byte gọi là **encoding** (hay *serialization* / *marshalling*), và chiều ngược lại gọi là **decoding** (*parsing*, *deserialization*, *unmarshalling*). *(Lưu ý: sách dùng từ "encoding" để tránh đụng độ thuật ngữ với "serialization" trong giao dịch ACID ở [[Ch07 - Transactions]], và encoding hoàn toàn không liên quan đến mã hóa bảo mật encryption).*

---

## 2. Language-Specific Formats & Bốn điểm gãy chí mạng

Hầu hết ngôn ngữ lập trình đều có thư viện dựng sẵn để encode object trong RAM ra chuỗi byte chỉ với vài dòng code: **Java** có `java.io.Serializable`, **Ruby** có `Marshal`, **Python** có `pickle`, hoặc thư viện bên thứ ba như **Kryo** cho Java. Dù rất tiện lợi cho các dữ liệu tạm thời (*transient*), chúng mắc phải **4 vấn đề nghiêm trọng**:

1. **Khóa chặt vào một ngôn ngữ (Language lock-in):** Dữ liệu encode bằng `pickle` hay `java.io.Serializable` gần như không thể đọc được từ ngôn ngữ khác, khiến bạn bị trói chặt vào ngôn ngữ hiện tại trong thời gian dài và không thể tích hợp với hệ thống của tổ chức khác.
2. **Lỗ hổng bảo mật nghiêm trọng (RCE):** Để khôi phục đúng kiểu object ban đầu, quá trình decode phải có quyền **khởi tạo bất kỳ class nào (instantiate arbitrary classes)**. Nếu kẻ tấn công lừa được ứng dụng decode một chuỗi byte độc hại, chúng có thể khởi tạo các class tùy ý và thực thi mã từ xa (*Remote Code Execution*).
3. **Thờ ơ với Versioning:** Các thư viện này sinh ra để dump nhanh dữ liệu tạm, nên thường bỏ qua bài toán khó nhằn của *forward* và *backward compatibility*.
4. **Hiệu năng và dung lượng kém:** Tốc độ CPU encode/decode và kích thước file kết quả thường không được tối ưu — tiêu biểu như Java built-in serialization nổi tiếng chậm và phình to.

---

## 3. JSON, XML, CSV và những "cái bẫy" tinh vi

Chuyển sang các định dạng chuẩn hóa đa ngôn ngữ, **JSON**, **XML** và **CSV** là những cái tên thống trị nhờ khả năng đọc hiểu bởi con người (*human-readable*) và sự phổ biến rộng rãi (XML thường bị chê là quá rườm rà; JSON thắng thế nhờ được tích hợp sẵn trong trình duyệt web). Tuy nhiên, ngoài những tranh cãi bề mặt về cú pháp, các định dạng văn bản này ẩn chứa nhiều vấn đề kỹ thuật tinh tế:

- **Sự mơ hồ về kiểu Số (Numbers):** Trong XML và CSV, bạn không thể phân biệt đâu là một con số và đâu là một chuỗi ký tự tình cờ toàn chữ số (trừ khi tra cứu một schema bên ngoài). JSON có phân biệt chuỗi và số, nhưng **lại không phân biệt số nguyên (integer) và số thực dấu phẩy động (floating-point)**, cũng không quy định độ chính xác.
  - *Ví dụ thực tế tại Twitter:* Các số nguyên lớn hơn $2^{53}$ không thể biểu diễn chính xác trong kiểu số thực chuẩn IEEE 754 double-precision (vốn là kiểu `Number` duy nhất của JavaScript). Twitter dùng số nguyên 64-bit làm ID cho mỗi tweet; nên API JSON của Twitter buộc phải trả về `id` **hai lần** — một lần dưới dạng JSON number và một lần dưới dạng chuỗi thập phân (`id_str`) — để ứng dụng JavaScript không làm sai lệch ID.
- **Không hỗ trợ chuỗi nhị phân (Binary strings):** JSON và XML hỗ trợ tốt chuỗi ký tự Unicode, nhưng không hỗ trợ chuỗi byte thô không có bảng mã ký tự. Để lách luật, người ta phải mã hóa dữ liệu nhị phân thành văn bản **Base64** (và dùng schema để báo hiệu cần giải mã Base64), làm **tăng kích thước dữ liệu thêm 33%**.
- **Schema tùy chọn & CSV lỏng lẻo:** XML Schema và JSON Schema khá mạnh nhưng rất phức tạp để học và triển khai, nên phần lớn công cụ JSON bỏ qua không dùng schema (buộc code ứng dụng phải hardcode logic chuyển đổi kiểu). CSV hoàn toàn không có schema; nếu ứng dụng thêm cột mới phải tự xử lý thủ công, và quy tắc escape dấu phẩy hay ký tự xuống dòng không phải parser nào cũng tuân thủ đúng.

Dẫu vậy, JSON, XML và CSV vẫn rất tuyệt vời cho vai trò **trao đổi dữ liệu giữa các tổ chức khác nhau (data interchange)** — nơi việc các bên đồng thuận được một định dạng chung quan trọng hơn nhiều so với độ nhỏ gọn.

---

## 4. Binary Encodings cho JSON/XML & Phân tích MessagePack

Khi dữ liệu chỉ lưu chuyển **nội bộ trong một tổ chức** và kích thước lên tới hàng terabyte, ta có động lực chọn định dạng nhị phân gọn nhẹ và parse nhanh hơn. Hàng loạt biến thể nhị phân của JSON (**MessagePack, BSON, BJSON, UBJSON, BISON, Smile**) và XML (**WBXML, Fast Infoset**) đã ra đời. Một số định dạng mở rộng thêm kiểu dữ liệu (như phân biệt integer với float, hỗ trợ binary string), nhưng nhìn chung **giữ nguyên mô hình dữ liệu không có schema (schemaless) của JSON/XML**.

Hãy xét bản ghi mẫu (Example 4-1) sẽ được dùng xuyên suốt Chương 4 để so sánh kích thước:

```json
{
    "userName": "Martin",
    "favoriteNumber": 1337,
    "interests": ["daydreaming", "hacking"]
}
```

Khi xóa hết khoảng trắng, bản JSON văn bản thuần tốn **81 bytes**. Khi mã hóa bằng **MessagePack**, kích thước giảm xuống còn **66 bytes** như minh họa chi tiết ở Figure 4-1:

![[fig-4-01.png]]
*Figure 4-1: Bản ghi mẫu (Example 4-1) được mã hóa bằng MessagePack (66 bytes).*

**Giải thích từng bước theo Figure 4-1:**
- **Byte đầu tiên (`0x83`):** 4 bit cao (`0x80`) báo hiệu đây là một *object*, 4 bit thấp (`0x03`) báo hiệu object này có **3 entries** (nếu có hơn 15 trường, MessagePack sẽ dùng mã chỉ thị khác để ghi số lượng trường trong 2 hoặc 4 byte).
- **Byte thứ hai (`0xa8`):** 4 bit cao (`0xa0`) báo hiệu một *chuỗi (string)*, 4 bit thấp (`0x08`) báo hiệu độ dài **8 bytes**. Theo sau là 8 byte ASCII của tên trường `userName` (`75 73 65 72 4e 61 6d 65`). Nhờ có tiền tố độ dài ở đầu, không cần ký tự phân cách hay escaping ở cuối chuỗi.
- **Tiếp theo (`0xa6`):** Chuỗi dài 6 bytes `Martin` (`4d 61 72 74 69 6e`).
- **Trường thứ hai:** `0xae` (chuỗi dài 14 bytes) + `favoriteNumber`, theo sau là `0xcd` (kiểu `uint16`) + 2 byte giá trị `05 39` (chính là số `1337` ở hệ thập lục phân).
- **Trường thứ ba:** `0xa9` (chuỗi dài 9 bytes) + `interests`, theo sau là `0x92` (mảng có **2 entries**), `0xab` (chuỗi dài 11 bytes) + `daydreaming`, và `0xa7` (chuỗi dài 7 bytes) + `hacking`.

> [!warning] Giới hạn cố hữu của Binary JSON (MessagePack, BSON...)
> Vì không có schema quy định trước, tất cả các định dạng Binary JSON **vẫn bắt buộc phải nhúng toàn bộ tên trường** (`userName`, `favoriteNumber`, `interests`) vào trong chuỗi byte. Do đó, mức tiết kiệm từ **81 bytes** xuống **66 bytes** là khá khiêm tốn và thường chưa đủ thuyết phục để đánh đổi khả năng đọc hiểu trực tiếp bằng mắt thường. Để nén xuống chỉ còn **32–34 bytes**, ta cần đến các định dạng dựa trên schema như [[02 - Thrift and Protocol Buffers]] và [[03 - Avro and The Merits of Schemas]].
