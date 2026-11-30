---
tags:
  - ddia
  - storage-engine
  - log-structured
  - hash-index
  - bitcask
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - Hash Indexes
  - Bitcask
related:
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[02 - SSTables and LSM-Trees]]"
  - "[[Ch01 - Reliable, Scalable, Maintainable]]"
---

# 01 - Hash Indexes and Bitcask

> [!important] Core Principle (Nguyên lý cốt lõi)
> Một cơ sở dữ liệu ở tầng cơ bản nhất chỉ làm hai việc: lưu trữ dữ liệu khi bạn đưa cho nó, và trả lại dữ liệu khi bạn hỏi. Bằng cách kết hợp một **append-only log** (chỉ ghi nối thêm vào cuối file để đạt tốc độ ghi tuần tự tối đa) với một **in-memory hash map** (ánh xạ từng key tới **byte offset** của giá trị mới nhất trên đĩa), chúng ta tạo ra một storage engine đạt hiệu năng đọc $O(1)$ chỉ với một lần disk seek và tốc độ ghi tuần tự cực cao — tiêu biểu là **Bitcask** trong **Riak**.

---

## 1. Bối cảnh & Bài toán: Cơ sở dữ liệu đơn giản nhất thế giới

Hãy bắt đầu bằng một mô hình cơ sở dữ liệu key-value tối giản nhất có thể, được viết chỉ bằng hai hàm Bash:

```bash
#!/bin/bash
db_set () {
    echo "$1,$2" >> database
}
db_get () {
    grep "^$1," database | sed -e "s/^$1,//" | tail -n 1
}
```

Khi chạy thử hai hàm này, ta có thể lưu trữ bất kỳ cặp `key` và `value` nào (ví dụ một chuỗi JSON) vào một file văn bản thuần có định dạng gần giống CSV (tạm bỏ qua vấn đề escape dấu phẩy):

```text
$ db_set 123456 '{"name":"London","attractions":["Big Ben","London Eye"]}'
$ db_set 42 '{"name":"San Francisco","attractions":["Golden Gate Bridge"]}'
$ db_get 42
{"name":"San Francisco","attractions":["Golden Gate Bridge"]}
```

Điều đáng chú ý nằm ở cách cập nhật dữ liệu. Nếu gọi `db_set` một lần nữa cho key `42`, giá trị cũ không hề bị ghi đè. Thay vào đó, hàm `db_set` đơn thuần **nối thêm (append)** một dòng mới vào cuối file `database`:

```text
$ db_set 42 '{"name":"San Francisco","attractions":["Exploratorium"]}'
$ cat database
123456,{"name":"London","attractions":["Big Ben","London Eye"]}
42,{"name":"San Francisco","attractions":["Golden Gate Bridge"]}
42,{"name":"San Francisco","attractions":["Exploratorium"]}
```

Vì file chứa cả phiên bản cũ lẫn phiên bản mới của cùng một key, nên hàm `db_get` phải dùng `tail -n 1` để lấy lần xuất hiện **sau cùng** trong file.

### Tại sao thiết kế ngây thơ này vừa rất tốt, lại vừa rất tệ?
Ở chiều ghi (`db_set`), hàm Bash hai dòng này thực chất có hiệu năng đáng kinh ngạc: thao tác nối thêm vào cuối file (**append-only**) là thao tác ghi đơn giản và nhanh nhất mà hệ điều hành có thể thực hiện trên ổ đĩa. Khái niệm **log** trong cuốn sách này không chỉ ám chỉ *application log* dạng văn bản cho con người đọc, mà được dùng theo nghĩa tổng quát: **một chuỗi các bản ghi chỉ cho phép nối thêm (append-only sequence of records)** — có thể là dữ liệu nhị phân chỉ dành cho chương trình đọc.

Tuy nhiên, ở chiều đọc (`db_get`), thiết kế này sụp đổ hoàn toàn khi dữ liệu lớn lên. Mỗi lần muốn tra cứu một key, `db_get` buộc phải quét toàn bộ file `database` từ đầu đến cuối để tìm tất cả các dòng khớp key đó. Độ phức tạp thuật toán của một lần tra cứu là $O(n)$: nếu số lượng bản ghi $n$ tăng gấp đôi, thời gian đọc cũng tăng gấp đôi.

Để giải quyết bài toán đọc $O(n)$, ta cần một cấu trúc dữ liệu phụ trợ gọi là **index** — một lượng siêu dữ liệu (metadata) lưu bên cạnh dữ liệu gốc, đóng vai trò như tấm biển chỉ đường giúp định vị nhanh vị trí bản ghi cần tìm. Nếu muốn tìm kiếm cùng một dữ liệu theo nhiều cách khác nhau, ta có thể cần nhiều index khác nhau. Nhưng điều này dẫn tới một đánh đổi nền tảng trong mọi hệ thống lưu trữ: **mọi index đều tăng tốc độ đọc, nhưng lại làm chậm tốc độ ghi**, bởi mỗi lần dữ liệu mới được ghi vào, các cấu trúc index liên quan cũng phải được cập nhật theo.

---

## 2. Cơ chế hoạt động chi tiết (Under the Hood): In-Memory Hash Map & Byte Offset

Ý tưởng đầu tiên để tăng tốc tra cứu cho file log append-only là tận dụng cấu trúc **hash map (hash table)** có sẵn trong RAM. Trong bộ nhớ chính, ta duy trì một hash map ánh xạ **mỗi key** tới **byte offset** chính xác trong file dữ liệu trên đĩa — nơi bắt đầu của bản ghi mới nhất mang key đó.

### Luồng Ghi (Write Path) & Luồng Đọc (Read Path)
- **Khi ghi (`Insert` hoặc `Update`):** Storage engine nối cặp `key-value` mới vào cuối file log hiện tại trên đĩa, ghi nhận vị trí byte offset vừa ghi, và cập nhật ngay con trỏ trong hash map trên RAM trỏ tới offset mới đó (nếu key đã tồn tại trước đó, con trỏ cũ trong RAM bị ghi đè bằng offset mới, còn bản ghi cũ trên đĩa tạm thời vẫn nằm yên ở đó).
- **Khi đọc (`Read`):** Khi ứng dụng hỏi một key, engine tra cứu hash map trong RAM để lấy ra byte offset tương ứng trên đĩa, thực hiện đúng một thao tác `seek` tới đúng byte đó và đọc giá trị ra. Thời gian tìm kiếm trên RAM là $O(1)$ và trên đĩa chỉ tốn tối đa **1 lần disk seek**. Thậm chí, nếu đoạn file đó đã được hệ điều hành lưu sẵn trong **filesystem cache** (page cache trong RAM), thao tác đọc sẽ không tốn bất kỳ disk I/O vật lý nào.

Để thấy rõ cách ánh xạ từng byte từ bộ nhớ xuống đĩa cứng diễn ra như thế nào, hãy quan sát cấu trúc của một hash index trỏ vào log file trong Figure 3-1:

![[fig-3-01.png]]
*Figure 3-1: Lưu trữ một log các cặp key-value theo định dạng giống CSV, được đánh chỉ mục bằng in-memory hash map.*

**Giải thích từng bước theo Figure 3-1:**
- Ở phía dưới là **Log-structured file on disk**, nơi mỗi ô vuông biểu diễn đúng **1 byte** dữ liệu tuần tự. Bản ghi đầu tiên bắt đầu tại **byte offset `0`** với chuỗi `123456,{"name":"London","attractions":["Big Ben","London Eye"]}\n` (chiếm 64 byte, từ byte 0 đến byte 63). Ngay sau ký tự xuống dòng `\n`, bản ghi thứ hai bắt đầu tại **byte offset `64`** với chuỗi `42,{"name":"San Francisco","attractions":["Golden Gate Bridge"]}\n` (kéo dài qua byte 120).
- Ở phía trên là **In-memory hash map** lưu cặp `key | byte offset`: key `123456` trỏ mũi tên thẳng tới byte `0`, còn key `42` trỏ mũi tên thẳng tới byte `64`. Khi có lệnh đọc key `42`, engine tra RAM thấy offset `64`, nhảy thẳng con trỏ đọc đĩa tới byte `64` và đọc cho tới hết dấu `\n` mà không cần chạm vào 64 byte đầu tiên.

Cách tiếp cận tưởng chừng đơn giản này lại hoàn toàn khả thi trong thực tế: đó chính là cơ chế lõi của **Bitcask** — storage engine mặc định của hệ quản trị cơ sở dữ liệu phân tán **Riak**. Bitcask đặc biệt tỏa sáng trong các workload mà **giá trị của mỗi key được cập nhật liên tục với tần suất cực cao, nhưng tổng số lượng key phân biệt (distinct keys) không quá lớn** — ví dụ: key là URL của một video mèo, còn value là bộ đếm số lượt phát được tăng lên mỗi khi có người bấm nút play. Số lượt ghi rất lớn, nhưng toàn bộ tập key đều nằm gọn trong RAM.

---

## 3. Cơ chế dọn dẹp & bảo trì: Segment Compaction & Merging

Nếu chúng ta chỉ mãi nối thêm dữ liệu vào một file duy nhất mà không bao giờ xóa bản ghi cũ, ổ đĩa chắc chắn sẽ cạn kiệt dung lượng. Giải pháp của Bitcask là chia nhỏ log thành các **segments** có kích thước cố định:

1. **Đóng segment (Freezing):** Khi file segment đang ghi đạt đến một ngưỡng kích thước nhất định (ví dụ vài megabyte hoặc gigabyte), storage engine đóng file đó lại (từ đây nó trở thành **immutable** — bất biến, không bao giờ bị sửa đổi nữa) và mở một file segment mới để tiếp nhận các lệnh ghi tiếp theo.
2. **Compaction:** Một luồng chạy ngầm (*background thread*) sẽ tiến hành **compaction** trên các segment đã đóng. Quá trình này đọc qua segment cũ, loại bỏ toàn bộ các key bị trùng lặp và chỉ giữ lại **giá trị cập nhật mới nhất** cho mỗi key.

Để hình dung lượng dữ liệu dư thừa được thu gọn ra sao trên ví dụ đếm lượt xem video mèo, hãy theo dõi quá trình compaction một segment trong Figure 3-2:

![[fig-3-02.png]]
*Figure 3-2: Nén (compaction) một log cập nhật key-value (đếm số lần mỗi video mèo được phát), chỉ giữ lại giá trị mới nhất cho mỗi key.*

**Giải thích từng bước theo Figure 3-2:**
- **Data file segment** ban đầu chứa tới 12 bản ghi nối tiếp nhau theo thời gian ghi: `mew: 1078`, `purr: 2103`, `purr: 2104`, `mew: 1079`, `mew: 1080`, `mew: 1081`, `purr: 2105`, `purr: 2106`, `purr: 2107`, `yawn: 511`, `purr: 2108`, `mew: 1082`.
- Khi mũi tên **Compaction process** chạy qua, nó quét từ đầu đến cuối segment, loại bỏ toàn bộ các bản ghi cũ bị ghi đè (`mew: 1078..1081`, `purr: 2103..2107`) và xuất ra **Compacted segment** chỉ còn đúng 3 bản ghi mới nhất: `yawn: 511`, `mew: 1082`, và `purr: 2108`.

3. **Merging:** Vì compaction thường làm kích thước segment thu nhỏ đi đáng kể (do một key thường bị ghi đè nhiều lần trong cùng một segment), tiến trình nền đồng thời **gộp (merge)** nhiều segment đã compact lại với nhau thành một file segment mới duy nhất, sạch sẽ.

Quá trình gộp và nén đồng thời trên nhiều segment diễn ra như minh họa ở Figure 3-3:

![[fig-3-03.png]]
*Figure 3-3: Thực hiện compaction và segment merging đồng thời.*

**Giải thích từng bước theo Figure 3-3:**
- Đầu vào gồm **Data file segment 1** (cũ hơn, chứa `yawn: 511`, `purr: 2108`, `mew: 1082` ở cuối) và **Data file segment 2** (mới hơn, tiếp tục ghi nhận các lượt xem mới như `scratch: 252`, `mew: 1087`, và `purr: 2114`).
- Tiến trình **Compaction and merging process** (ký hiệu dấu `+`) gộp cả hai segment lại thành **Merged segments 1 and 2**: vì `mew` và `purr` xuất hiện ở cả hai segment, hệ thống loại bỏ `mew: 1082` và `purr: 2108` ở segment 1 để giữ lại giá trị mới nhất từ segment 2 (`mew: 1087`, `purr: 2114`), đồng thời giữ lại `yawn: 511` (chỉ có ở segment 1) và `scratch: 252` (chỉ có ở segment 2).

4. **Hoán đổi nguyên tử (Atomic Switch):** Trong suốt thời gian background thread thực hiện compaction và merging, các yêu cầu đọc và ghi từ client vẫn được phục vụ hoàn toàn bình thường trên các file segment cũ. Ngay khi file merged segment mới được ghi xong hoàn toàn xuống đĩa, engine chuyển hướng các yêu cầu đọc sang dùng file mới này (cùng hash map mới tương ứng) và xóa bỏ các file segment cũ.

Lúc này, thay vì chỉ có một hash map duy nhất, **mỗi segment sẽ sở hữu một in-memory hash map riêng**. Khi cần đọc một key, storage engine kiểm tra hash map của segment mới nhất trước; nếu không thấy, nó lùi sang kiểm tra hash map của segment mới thứ hai, và cứ thế lùi dần về quá khứ. Nhờ quá trình merging liên tục giữ cho tổng số lượng segment ở mức nhỏ, một truy vấn đọc hiếm khi phải dò qua nhiều hash map.

---

## 4. Xử lý sự cố & Giới hạn (Edge Cases & Failure Modes)

Để biến ý tưởng trên thành một storage engine chạy ổn định trong môi trường production, hàng loạt vấn đề kỹ thuật tinh tế phải được giải quyết triệt để:

- **Định dạng file nhị phân (Binary Format):** Định dạng CSV như ví dụ Bash ban đầu rất tệ cho log thực tế vì tốn công xử lý ký tự thoát (escaping) nếu value chứa dấu phẩy hoặc ký tự xuống dòng. Bitcask sử dụng **binary format**: ghi độ dài chuỗi (theo byte) ở đầu bản ghi, theo sau là chuỗi byte thô (*raw bytes*).
- **Xóa bản ghi (Deleting Records & Tombstone):** Vì các segment cũ là bất biến và không thể xóa trực tiếp một dòng ở giữa file, thao tác xóa một key được thực hiện bằng cách nối thêm vào log hiện tại một bản ghi xóa đặc biệt gọi là **tombstone** (*bia mộ*). Khi tiến trình nền chạy merge các segment, nếu gặp tombstone, nó sẽ hiểu rằng key này đã bị xóa và loại bỏ toàn bộ các giá trị trước đó của key đó khỏi file kết quả.
- **Khôi phục sau sự cố (Crash Recovery via Snapshots):** Toàn bộ các hash map chỉ nằm trên RAM, nên nếu tiến trình database bị khởi động lại (restart) hoặc crash, toàn bộ index trên RAM sẽ biến mất. Về lý thuyết, engine có thể đọc lại toàn bộ từng file segment từ đầu đến cuối để dựng lại hash map, nhưng việc này cực kỳ chậm nếu dung lượng segment lên tới hàng chục hoặc trăm gigabyte, khiến thời gian khởi động lại server trở nên thảm họa. Bitcask giải quyết bằng cách **lưu định kỳ một bản snapshot của từng segment hash map xuống đĩa**, giúp nạp lại index vào RAM nhanh hơn gấp bội khi restart.
- **Bản ghi bị ghi dở (Partially Written Records):** Máy chủ có thể mất điện hoặc crash ngay giữa lúc đang nối thêm một bản ghi vào cuối log. Các file của Bitcask đính kèm **checksums** vào mỗi bản ghi, cho phép phát hiện và bỏ qua phần dữ liệu bị ghi dở/hỏng ở cuối file khi khôi phục.
- **Kiểm soát đồng thời (Concurrency Control):** Vì mọi thao tác ghi đều nối tuần tự vào cuối một file segment đang mở, lựa chọn triển khai phổ biến và an toàn nhất là chỉ sử dụng **một luồng ghi duy nhất (single writer thread)**. Ngược lại, vì các segment đã đóng hoàn toàn bất biến (*immutable*), chúng có thể được **nhiều luồng đọc truy cập đồng thời (multiple concurrent readers)** mà không cần cơ chế khóa phức tạp.

### Tại sao Append-Only lại ưu việt đến vậy?
Thoạt nhìn, việc không ghi đè tại chỗ (overwrite in place) mà cứ nối thêm rồi lại chạy nền dọn dẹp có vẻ rất lãng phí. Nhưng trên thực tế, thiết kế append-only mang lại ba lợi ích khổng lồ:
1. **Ghi tuần tự (Sequential Writes):** Cả việc nối thêm log lẫn việc gộp segment đều là thao tác ghi tuần tự, nhanh hơn gấp nhiều lần so với ghi ngẫu nhiên (random writes), đặc biệt trên ổ đĩa từ quay (HDD) và ở một mức độ nhất định cả trên ổ thể rắn (SSD).
2. **Đơn giản hóa Concurrency và Crash Recovery:** Vì segment là bất biến hoặc chỉ nối thêm, hệ thống không bao giờ gặp tình huống thảm họa khi máy sập giữa lúc đang ghi đè một giá trị, để lại trên đĩa một file chứa nửa giá trị cũ trộn lẫn với nửa giá trị mới (*torn write*).
3. **Tránh phân mảnh file (Fragmentation):** Quá trình gộp các segment cũ liên tục dồn dữ liệu lại gọn gàng, loại bỏ hoàn toàn các lỗ hổng dung lượng trống bị để lại bởi các bản ghi đã cập nhật hoặc đã xóa.

> [!warning] Hai giới hạn chí mạng khiến Hash Index không thể dùng làm chuẩn chung
> Dù rất nhanh cho point-lookup, mô hình Hash Index kiểu Bitcask có hai nhược điểm không thể khắc phục:
> 1. **Toàn bộ Hash Table bắt buộc phải vừa trong RAM:** Nếu số lượng key phân biệt quá lớn vượt quá dung lượng bộ nhớ khả dụng, thiết kế này sụp đổ. Về nguyên tắc ta có thể đưa hash map xuống đĩa, nhưng một *on-disk hash map* hoạt động cực kỳ kém hiệu quả: nó đòi hỏi quá nhiều random access I/O, chi phí mở rộng (rehashing) khi bảng đầy rất đắt đỏ, và logic xử lý đụng độ (hash collisions) rất phức tạp.
> 2. **Thất bại hoàn toàn với Range Queries:** Hash map băm key ra các vị trí ngẫu nhiên và không duy trì thứ tự sắp xếp. Bạn không thể dễ dàng quét qua tất cả các key nằm trong dải từ `kitty00000` đến `kitty99999` — bạn buộc phải băm và tra cứu từng key một trong số 100.000 key đó một cách rời rạc.
>
> *Chính hai giới hạn này là động lực trực tiếp dẫn đến sự ra đời của [[02 - SSTables and LSM-Trees]].*
