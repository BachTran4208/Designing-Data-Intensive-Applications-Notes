---
tags:
  - ddia
  - encoding
  - evolution
  - thrift
  - protobuf
  - schema-evolution
part: "Part I - Foundations of Data Systems"
chapter: "Ch04"
status: complete
aliases:
  - Apache Thrift
  - Protocol Buffers
  - Protobuf
  - Field Tags
related:
  - "[[Ch04 - Encoding and Evolution]]"
  - "[[01 - Formats for Encoding Data (Language-Specific, JSON, XML, Binary)]]"
  - "[[03 - Avro and The Merits of Schemas]]"
---

# 02 - Thrift and Protocol Buffers

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Apache Thrift** (Facebook) và **Protocol Buffers / Protobuf** (Google) đạt được kích thước nén nhỏ gọn vượt trội so với Binary JSON bằng cách **bắt buộc dùng Schema** và **loại bỏ hoàn toàn tên trường (field names)** khỏi dữ liệu nhị phân. Thay vào đó, mỗi trường được định danh bằng một con số nguyên gọi là **field tag** (`1`, `2`, `3`...), đóng vai trò là chiếc neo bất biến giúp duy trì cả *forward* và *backward compatibility* khi schema tiến hóa.

---

## 1. Bối cảnh & Định nghĩa Schema (IDL)

Cả Thrift và Protocol Buffers (đều được mã nguồn mở vào giai đoạn 2007–2008) đều yêu cầu bạn định nghĩa trước cấu trúc dữ liệu bằng ngôn ngữ mô tả giao diện (**IDL** — *Interface Definition Language*). Với bản ghi `Person` ở Example 4-1:

**Trong Thrift IDL:**
```thrift
struct Person {
  1: required string       userName,
  2: optional i64          favoriteNumber,
  3: optional list<string> interests
}
```

**Trong Protocol Buffers:**
```protobuf
message Person {
    required string user_name       = 1;
    optional int64  favorite_number = 2;
    repeated string interests       = 3;
}
```

Cả hai thư viện đều đi kèm công cụ **code generation**: biên dịch file schema thành các class/struct trong ngôn ngữ lập trình bạn chọn (Java, C++, Go, Python...), để code ứng dụng gọi trực tiếp khi encode/decode.

*(Lưu ý tinh tế về `required` và `optional`: Hai từ khóa này hoàn toàn **không tạo ra sự khác biệt nào trong chuỗi byte nhị phân** được mã hóa. Khác biệt duy nhất là `required` bật một bước kiểm tra lúc chạy — runtime check — báo lỗi nếu trường đó bị bỏ trống, giúp bắt bug sớm).*

---

## 2. Cơ chế hoạt động chi tiết (Under the Hood): BinaryProtocol, CompactProtocol & Protobuf

Thrift có hai định dạng mã hóa nhị phân đa ngôn ngữ phổ biến (ngoài DenseProtocol chỉ hỗ trợ C++ và 2 định dạng JSON): **BinaryProtocol** và **CompactProtocol**.

### 2.1 Thrift BinaryProtocol (59 bytes)
Mã hóa bản ghi mẫu bằng Thrift `BinaryProtocol` tốn **59 bytes** (nhỏ hơn 66 bytes của MessagePack), như thể hiện trong Figure 4-2:

![[fig-4-02.png]]
*Figure 4-2: Bản ghi mẫu được mã hóa bằng Thrift BinaryProtocol (59 bytes).*

**Giải thích từng bước theo Figure 4-2:**
- Tương tự MessagePack, mỗi trường đều có **type annotation** (chỉ định kiểu chuỗi, số nguyên, danh sách...) và **length indication** (độ dài chuỗi hoặc số phần tử trong list). Các chuỗi `"Martin"`, `"daydreaming"`, `"hacking"` vẫn mã hóa dạng UTF-8/ASCII.
- **Điểm khác biệt cốt lõi:** Hoàn toàn **không có tên trường** (`userName`, `favoriteNumber`, `interests`). Thay vào đó là **field tag** 2 byte:
  - Trường 1: `0b` (`type 11 = string`) + `00 01` (`field tag = 1`) + `00 00 00 06` (`length 6`) + `"Martin"`.
  - Trường 2: `0a` (`type 10 = i64`) + `00 02` (`field tag = 2`) + 8 byte số nguyên 64-bit `00 00 00 00 00 00 05 39` (`1337`).
  - Trường 3: `0f` (`type 15 = list`) + `00 03` (`field tag = 3`) + `0b` (`item type 11 = string`) + `00 00 00 02` (`2 list items`) + từng phần tử kèm độ dài 4 byte + byte kết thúc struct `00` (`end of struct`).

### 2.2 Thrift CompactProtocol (34 bytes)
Về mặt ngữ nghĩa, `CompactProtocol` giống hệt `BinaryProtocol`, nhưng nén toàn bộ bản ghi xuống chỉ còn **34 bytes** (Figure 4-3):

![[fig-4-03.png]]
*Figure 4-3: Bản ghi mẫu được mã hóa bằng Thrift CompactProtocol (34 bytes).*

**Giải thích từng bước theo Figure 4-3:**
1. **Gộp field tag và type vào chung 1 byte:** Thay vì tốn 3 byte như BinaryProtocol, byte `18` (`0001 1000`) chứa cả `field tag = 1` (4 bit cao) và `type 8 (string)` (4 bit thấp). Các trường tiếp theo dùng delta tag (`field tag += 1`): `16` (`field tag += 1`, `type 6 = i64`) và `19` (`field tag += 1`, `type 9 = list`). Byte `28` (`0010 1000`) gộp số lượng phần tử (`2 list items`) và kiểu phần tử (`item type 8 = string`) vào chung 1 byte.
2. **Variable-length integers (Varints):** Thay vì tốn trọn 8 byte cho số `1337`, `CompactProtocol` mã hóa `1337` chỉ trong **2 bytes (`f2 14`)**, trong đó bit cao nhất của mỗi byte đóng vai trò cờ báo hiệu còn byte tiếp theo hay không (kèm bit dấu `sign`). Nhờ vậy, các số từ `-64` đến `63` chỉ tốn 1 byte, từ `-8192` đến `8191` tốn 2 bytes, số càng nhỏ càng tiết kiệm.

### 2.3 Protocol Buffers (33 bytes)
Protocol Buffers chỉ có duy nhất một định dạng nhị phân, áp dụng kỹ thuật bit-packing hơi khác một chút nhưng rất tương đồng với `CompactProtocol`, nén cùng bản ghi xuống còn **33 bytes** (Figure 4-4):

![[fig-4-04.png]]
*Figure 4-4: Bản ghi mẫu được mã hóa bằng Protocol Buffers (33 bytes).*

**Giải thích từng bước theo Figure 4-4:**
- Byte đầu `0a` (`00001 010`) gộp `field tag = 1` và `type 2 (string)` (wire type length-delimited), theo sau là độ dài `06` và `"Martin"`.
- Byte `10` (`00010 000`) là `field tag = 2` và `type 0 (varint)`, theo sau là `1337` được mã hóa dạng varint 2 byte **`b9 0a`** (chia 11 bit của `1337` thành các nhóm 7 bit theo thứ tự little-endian, bit đầu tiên `1` ở byte `b9` báo còn byte sau, bit `0` ở `0a` báo kết thúc).
- **Chi tiết đặc biệt về `repeated`:** Protobuf không có kiểu `list` hay `array` riêng, mà dùng từ khóa `repeated` bên cạnh `required`/`optional`. Trong Figure 4-4, danh sách `interests` được mã hóa bằng cách **lặp lại chính `field tag = 3`** (`1a`, tức `00011 010`) nhiều lần trong bản ghi: một lần `1a 0b "daydreaming"` và một lần `1a 07 "hacking"` (và không cần byte kết thúc struct `00` như Thrift).

---

## 3. Field Tags & Quy tắc Schema Evolution

Một bản ghi đã mã hóa đơn giản là sự nối tiếp nhau của các trường; mỗi trường được định danh bằng **field tag** (`1`, `2`, `3`) và chú thích kiểu dữ liệu (**datatype**). Nếu một trường không được gán giá trị, nó đơn giản bị bỏ qua không ghi vào chuỗi byte. Từ cơ chế này, ta rút ra các quy tắc vàng cho **schema evolution**:

- **Đổi tên trường (Rename field):** Hoàn toàn an toàn! Vì dữ liệu nhị phân không bao giờ chứa tên trường. **Nhưng tuyệt đối không được đổi `field tag`** của một trường cũ, nếu không toàn bộ dữ liệu đã lưu trước đó sẽ trở thành vô nghĩa.
- **Thêm trường mới (Forward & Backward compatibility):**
  - Bạn có thể thêm trường mới miễn là cấp cho nó một **tag number mới chưa từng dùng**. Khi **code cũ** đọc dữ liệu do **code mới** ghi ra và gặp một tag number lạ mà nó không biết, nó chỉ cần nhìn vào *datatype annotation* đi kèm để biết cần **nhảy qua (skip) bao nhiêu byte** $\rightarrow$ đảm bảo **Forward compatibility**.
  - Khi **code mới** đọc dữ liệu do **code cũ** ghi ra, các tag cũ vẫn giữ nguyên ý nghĩa $\rightarrow$ đảm bảo **Backward compatibility**. **Ràng buộc bắt buộc:** Trường mới thêm vào **không được phép đánh dấu `required`**, vì dữ liệu cũ sẽ không có trường đó và runtime check của code mới sẽ ném lỗi! Mọi trường thêm mới sau lần triển khai đầu tiên bắt buộc phải là `optional` hoặc có giá trị mặc định.
- **Xóa trường (Remove field):** Ngược lại với thêm trường: bạn **chỉ có thể xóa một trường `optional`** (một trường `required` không bao giờ được xóa), và **tuyệt đối không được tái sử dụng lại tag number** của trường đã xóa đó (vì đâu đó vẫn có dữ liệu cũ mang tag cũ, và code mới phải bỏ qua nó thay vì hiểu nhầm sang nghĩa mới).

### Thay đổi kiểu dữ liệu (Datatypes)
- Việc đổi kiểu dữ liệu (ví dụ từ `32-bit int` sang `64-bit int`) có thể thực hiện được nhưng tiềm ẩn rủi ro mất độ chính xác hoặc cắt cụt dữ liệu (*truncation*): code mới đọc số 32-bit cũ dễ dàng (chỉ cần điền thêm bit 0), nhưng code cũ đọc số 64-bit mới sẽ bị cắt cụt nếu giá trị vượt quá 32-bit.
- **Điểm thú vị của Protobuf `repeated`:** Nhờ cơ chế lặp lại field tag trong Figure 4-4, Protobuf cho phép bạn **đổi một trường `optional` (đơn giá trị) thành `repeated` (đa giá trị)**: code mới đọc dữ liệu cũ sẽ thấy một list có 0 hoặc 1 phần tử; code cũ đọc dữ liệu mới sẽ chỉ nhìn thấy phần tử cuối cùng của list. Ngược lại, Thrift có kiểu `list<T>` riêng nên không tiến hóa từ đơn trị sang đa trị kiểu này được, nhưng lại hỗ trợ tốt các danh sách lồng nhau (*nested lists*).
