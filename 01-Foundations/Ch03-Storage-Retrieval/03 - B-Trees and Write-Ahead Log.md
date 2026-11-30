---
tags:
  - ddia
  - storage-engine
  - page-oriented
  - b-tree
  - wal
part: "Part I - Foundations of Data Systems"
chapter: "Ch03"
status: complete
aliases:
  - B-Trees
  - B+ Trees
  - Write-Ahead Log
  - WAL
related:
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[02 - SSTables and LSM-Trees]]"
  - "[[04 - LSM-Trees vs B-Trees Trade-offs]]"
  - "[[Ch07 - Transactions]]"
---

# 03 - B-Trees and Write-Ahead Log

> [!important] Core Principle (Nguyên lý cốt lõi)
> Được giới thiệu từ năm 1970 và trở nên "phổ biến ở khắp mọi nơi" chưa đầy một thập kỷ sau đó, **B-Tree** vẫn là cấu trúc chỉ mục tiêu chuẩn trong hầu hết các cơ sở dữ liệu quan hệ (RDBMS) và nhiều hệ thống NoSQL. Khác hoàn toàn với triết lý nối thêm (append-only) của log-structured engines, B-Tree chia cơ sở dữ liệu thành các **page kích thước cố định** (truyền thống là **4 KB**) tương ứng trực tiếp với cấu trúc block của đĩa cứng, và thực hiện thao tác **ghi đè tại chỗ (update-in-place)**.

---

## 1. Bối cảnh & Triết lý thiết kế: Page-Oriented Storage

Các chỉ mục log-structured như [[02 - SSTables and LSM-Trees|LSM-Trees]] chia cơ sở dữ liệu thành các segment có kích thước biến thiên (thường vài megabyte trở lên) và luôn ghi một segment theo cách tuần tự. Ngược lại, **B-Tree** tiếp cận phần cứng theo một triết lý hoàn toàn khác:

- B-Tree chia nhỏ cơ sở dữ liệu thành các khối hoặc trang có **kích thước cố định (fixed-size blocks / pages)**, truyền thống là **4 KB** (đôi khi lớn hơn), và mỗi lần đọc hoặc ghi đúng một page. Thiết kế này ánh xạ sát với phần cứng đĩa bên dưới, bởi bản thân ổ đĩa cũng được tổ chức thành các block kích thước cố định.
- Giống như SSTables, B-Tree vẫn giữ các cặp `key-value` được **sắp xếp theo thứ tự key**, cho phép thực hiện hiệu quả cả tra cứu đơn lẻ lẫn các truy vấn theo dải (*range queries*).

---

## 2. Cơ chế hoạt động chi tiết (Under the Hood): Cấu trúc Cây, Đọc & Tách Page

Mỗi page trên đĩa được định danh bằng một địa chỉ hoặc vị trí vật lý, cho phép một page tham chiếu tới một page khác — hoạt động giống hệt con trỏ trong RAM, nhưng nằm trên đĩa. Nhờ các tham chiếu page này, ta dựng nên một cây phân cấp các trang như minh họa trong Figure 3-6:

![[fig-3-06.png]]
*Figure 3-6: Tra cứu một key bằng chỉ mục B-Tree (`Look up user_id = 251`).*

### Luồng Đọc (Read Path) & Branching Factor
Một page được chỉ định làm **root** của B-Tree; mọi thao tác tra cứu key đều bắt đầu từ đây. Root page chứa nhiều key ranh giới và các tham chiếu (`ref`) tới **child pages**, trong đó mỗi child page chịu trách nhiệm cho một dải key liên tục.

**Giải thích từng bước theo Figure 3-6:**
- Giả sử ta cần thực hiện truy vấn `"Look up user_id = 251"`. Bắt đầu tại **root page** ở trên cùng chứa các mốc ranh giới `100`, `200`, `300`, `400`, `500`, ta thấy `251` thỏa mãn `200 <= key < 300`, nên đi theo mũi tên nét liền ở giữa xuống interior page con tương ứng.
- Interior page này tiếp tục chia nhỏ dải `200–300` thành các khoảng con với các mốc `210`, `230`, `250`, `270`, `290`. Vì `251` nằm trong khoảng `250 <= key < 270`, ta đi theo mũi tên nét liền kế tiếp xuống **leaf page** ở dưới cùng.
- Tại leaf page này, ta thấy trực tiếp các key riêng lẻ `[ 250 | val | 251 | val | 252 | val | 253 | val | 254 | val ]` — nơi giá trị (`val`) có thể nằm trực tiếp bên trong page (*inline*) hoặc là tham chiếu tới page nơi lưu giá trị thực tế.

Số lượng tham chiếu tới child pages nằm trong một page được gọi là **branching factor** (hệ số phân nhánh). Trong Figure 3-6, branching factor là **6** (6 ô `ref` ở root page); nhưng trong thực tế, tùy thuộc vào dung lượng cần để lưu địa chỉ page và các key ranh giới, branching factor thường đạt **vài trăm**. Nhờ thuật toán giữ cây luôn cân bằng, một B-Tree chứa $n$ key luôn có độ sâu là $O(\log n)$. Hầu hết các cơ sở dữ liệu thực tế đều nằm gọn trong một cây B-Tree chỉ sâu **3 hoặc 4 tầng** — nghĩa là bạn chỉ cần đi qua rất ít tham chiếu page để tìm thấy dữ liệu. Để hình dung sức chứa: **một cây B-Tree 4 tầng với kích thước page 4 KB và branching factor 500 có thể lưu trữ tới 256 TB dữ liệu**.

### Luồng Ghi (Write Path) & Node Splitting
- **Cập nhật key đã tồn tại:** Engine tìm xuống leaf page chứa key đó, thay đổi giá trị ngay bên trong page và **ghi đè toàn bộ page đó trở lại đúng vị trí cũ trên đĩa** (*update-in-place*). Vì vị trí vật lý của page không đổi, mọi tham chiếu từ parent page trỏ tới nó vẫn giữ nguyên hiệu lực.
- **Thêm key mới & Node Splitting:** Engine tìm leaf page có dải key bao phủ key mới và chèn nó vào đó. Nếu page không còn đủ chỗ trống để chứa thêm key mới, page đó sẽ bị **tách đôi (split) thành hai page đầy một nửa (two half-full pages)**, và **parent page** ở tầng trên phải được cập nhật lại để bổ sung ranh giới chia dải mới cùng con trỏ tới hai page con vừa tách. *(Lưu ý: thao tác chèn vào B-Tree khá trực quan, nhưng thao tác xóa key mà vẫn giữ cây cân bằng lại phức tạp hơn đáng kể).*

Để thấy rõ cách B-Tree tự mở rộng khi một leaf page bị đầy, hãy theo dõi thao tác chèn thêm key `334` trong Figure 3-7:

![[fig-3-07.png]]
*Figure 3-7: Mở rộng một B-Tree bằng cách tách trang (splitting a page).*

**Giải thích từng bước theo Figure 3-7:**
- **Trước khi chèn (nửa trên):** Parent page có các mốc `310`, `333`, `345` (vẫn còn phần `(spare space)`), và con trỏ `333 <= key < 345` trỏ tới một leaf page đã kín chỗ hoàn toàn: `[ 333 | val | 335 | val | 337 | val | 340 | val | 342 | val ]`.
- **Sau khi chèn key `334` (`After adding key 334:` ở nửa dưới):** Vì leaf page cũ không còn chỗ chứa `334`, nó bị tách làm hai page mới đều còn dư `(spare space)`: page bên trái chứa `[ 333 | val | 334 | val | 335 | val ]` (cho dải `333 <= key < 337`), và page bên phải chứa `[ 337 | val | 340 | val | 342 | val ]` (cho dải `337 <= key < 345`). Đồng thời, parent page được cập nhật để chèn thêm mốc ranh giới mới **`337`** và hai con trỏ `ref` trỏ xuống hai leaf page vừa tách.

---

## 3. Xử lý sự cố & Giới hạn (Edge Cases & Failure Modes)

Thao tác ghi nền tảng của B-Tree là **ghi đè một page trên đĩa bằng dữ liệu mới** mà không làm thay đổi địa chỉ của page đó. Trên ổ đĩa từ quay (HDD), việc ghi đè có nghĩa là di chuyển đầu đọc cơ học tới đúng track, chờ đĩa quay đúng sector tới bên dưới và ghi đè dữ liệu. Trên ổ SSD, mọi thứ còn phức tạp hơn vì SSD bắt buộc phải xóa và ghi lại cả một block nhớ khá lớn của chip flash mỗi lần sửa đổi.

### Kịch bản thảm họa khi Crash (Orphan Page) & Write-Ahead Log (WAL)
> [!warning] Rủi ro hỏng chỉ mục khi mất điện giữa chừng
> Một số thao tác của B-Tree buộc phải **ghi đè nhiều page khác nhau cùng một lúc**. Ví dụ điển hình là khi tách trang (**node splitting**): engine phải ghi hai page con vừa tách xuống đĩa, đồng thời ghi đè cả **parent page** để cập nhật tham chiếu tới hai page con mới. Nếu cơ sở dữ liệu bị crash hoặc mất điện sau khi mới ghi xong một vài page (chẳng hạn đã ghi 2 page con nhưng chưa kịp ghi parent page), cấu trúc B-Tree sẽ bị hỏng nghiêm trọng — xuất hiện các **orphan page** (trang mồ côi) không thuộc về bất kỳ parent nào và dữ liệu bị sai lệch.

Để B-Tree chống chịu được sự cố crash, hầu hết các triển khai B-Tree đều duy trì một cấu trúc dữ liệu bổ sung trên đĩa: **Write-Ahead Log (WAL)**, còn được gọi là **redo log**. Đây là một file **append-only** mà **mọi thay đổi đối với B-Tree bắt buộc phải được ghi vào đó trước** khi được phép áp dụng lên các page của chính cây B-Tree. Khi cơ sở dữ liệu khởi động lại sau một vụ crash, nó sẽ đọc WAL để khôi phục cây B-Tree trở về trạng thái nhất quán hoàn toàn.

### Kiểm soát đồng thời (Concurrency Control) với Latches
Một hệ quả phức tạp khác của việc ghi đè page tại chỗ là vấn đề truy cập đồng thời: nếu nhiều luồng (threads) cùng đọc và sửa đổi cây B-Tree một lúc, một luồng đọc có thể nhìn thấy cây ở trạng thái dở dang không nhất quán (ví dụ ngay giữa lúc một page đang bị split). Do đó, B-Tree bắt buộc phải bảo vệ các cấu trúc dữ liệu của mình bằng **latches** (*lightweight locks* — các khóa hạng nhẹ cấp độ cấu trúc dữ liệu). Ở khía cạnh này, các hệ thống log-structured đơn giản hơn nhiều vì toàn bộ việc gộp segment được thực hiện lặng lẽ ở nền mà không đụng chạm tới các truy vấn đang chạy, sau đó chỉ thực hiện hoán đổi nguyên tử (*atomic swap*) từ các segment cũ sang segment mới.

---

## 4. Các tối ưu hóa B-Tree & Ứng dụng thực tế

Vì B-Tree đã tồn tại qua nhiều thập kỷ, giới kỹ thuật đã phát triển hàng loạt tối ưu hóa tinh vi xoay quanh cấu trúc này:

- **Copy-on-Write (CoW) thay thế cho WAL:** Thay vì ghi đè page tại chỗ và duy trì một file WAL để phục hồi crash, một số cơ sở dữ liệu (tiêu biểu là **LMDB**) áp dụng cơ chế *copy-on-write*. Một page bị sửa đổi sẽ được ghi ra một **vị trí mới hoàn toàn**, và một phiên bản mới của các parent page dọc theo đường đi lên root cũng được tạo ra để trỏ tới vị trí mới đó. Cách tiếp cận này đồng thời rất hữu ích cho việc kiểm soát đồng thời (*Snapshot Isolation*, sẽ bàn kỹ ở [[Ch07 - Transactions]]).
- **Viết tắt Key (Key Abbreviation):** Ta có thể tiết kiệm không gian trong mỗi page bằng cách không lưu toàn bộ key dài dòng, mà chỉ lưu phần tiền tố viết tắt vừa đủ để làm ranh giới phân chia giữa các dải key — đặc biệt là ở các *interior pages* (vốn chỉ cần định hướng chứ không cần chứa dữ liệu). Nhồi nhét được nhiều key hơn vào một page giúp cây có **branching factor cao hơn**, từ đó **giảm số tầng (depth)** của cây. *(Biến thể chỉ lưu dữ liệu thực ở leaf page và viết tắt key ở interior page thường được gọi là **B+ tree**, nhưng tối ưu này phổ biến đến mức người ta ít khi phân biệt nó với các biến thể B-Tree khác).*
- **Bố trí Leaf Pages tuần tự trên đĩa:** Về mặt lý thuyết, các page của B-Tree có thể nằm rải rác ở bất kỳ đâu trên đĩa; không có gì đảm bảo hai page chứa hai dải key kề nhau sẽ nằm cạnh nhau về mặt vật lý. Nếu một truy vấn cần quét tuần tự một dải key rộng, việc nhảy cóc từng page như vậy có thể gây ra một lần disk seek cho mỗi page đọc vào. Nhiều B-Tree cố gắng sắp xếp sao cho các leaf page nằm liên tiếp nhau trên đĩa, nhưng rất khó duy trì thứ tự vật lý này khi cây phình to và split liên tục. Ngược lại, vì LSM-Tree viết lại toàn bộ các segment lớn trong một lần merge, nó dễ dàng giữ các key tuần tự nằm sát cạnh nhau trên đĩa hơn.
- **Sibling Pointers:** Bổ sung thêm con trỏ trên mỗi leaf page trỏ trực tiếp sang hai leaf page hàng xóm bên trái và bên phải, giúp việc quét dải key theo thứ tự diễn ra mượt mà mà không cần phải nhảy ngược lên parent page.
- **Fractal Trees:** Các biến thể như *fractal trees* vay mượn một số ý tưởng từ log-structured storage (đệm các thay đổi ở các nút trung gian) để giảm số lượng disk seeks khi ghi *(và dù mang tên như vậy, chúng không liên quan gì đến hình học fractal)*.
