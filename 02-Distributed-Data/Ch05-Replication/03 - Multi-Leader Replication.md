---
tags:
  - ddia
  - replication
  - multi-leader
  - write-conflicts
  - crdt
  - topology
part: "Part II - Distributed Data"
chapter: "Ch05"
status: complete
aliases:
  - Multi-Leader Replication
  - Master-Master Replication
  - Write Conflicts
  - CRDTs
related:
  - "[[Ch05 - Replication]]"
  - "[[01 - Leaders and Followers (Single-Leader Replication)]]"
  - "[[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]"
  - "[[Ch07 - Transactions]]"
---

# 03 - Multi-Leader Replication

> [!important] Core Principle (Nguyên lý cốt lõi)
> Single-leader replication có một điểm nghẽn lớn: **mọi lệnh ghi đều phải đi qua một Leader duy nhất** — nếu mất kết nối tới Leader, bạn không thể ghi. **Multi-Leader Replication** (*master–master* hoặc *active/active*) cho phép nhiều node cùng nhận lệnh ghi và đồng thời đóng vai trò Follower của các Leader khác. Tuy nhiên, nó mang theo cơn ác mộng **Write Conflicts** (xung đột ghi), khiến nhiều chuyên gia coi đây là "vùng đất nguy hiểm nên tránh nếu có thể".

---

## 1. Bối cảnh & 3 Trường hợp sử dụng hợp lý

Trong một datacenter duy nhất, multi-leader gần như không bao giờ đáng để đánh đổi sự phức tạp. Nó chỉ thực sự hợp lý trong 3 kịch bản sau:

### 1.1 Vận hành đa Datacenter (Multi-Datacenter Operation)
Khi bạn triển khai bản sao ở nhiều datacenter khác nhau (để chịu lỗi mất cả datacenter hoặc ở gần người dùng hơn), cấu hình single-leader buộc mọi lệnh ghi từ khắp thế giới phải vượt đại dương về đúng một datacenter chứa Leader. Với **multi-leader**, bạn đặt **một Leader ở mỗi datacenter** như Figure 5-6:

![[fig-5-06.png]]
*Figure 5-6: Multi-leader replication giữa nhiều datacenter.*

**Giải thích theo Figure 5-6:**
- Bên trong `Datacenter 1` và `Datacenter 2`, các `read-write queries` của người dùng khu vực đó đi thẳng vào `leader` cục bộ, rồi sao chép `changes` sang `follower` trong cùng datacenter như bình thường.
- Giữa hai datacenter, `leader` ở Datacenter 1 gửi luồng thay đổi sang `leader` ở Datacenter 2 và ngược lại — đi qua khối **`conflict resolution`** để xử lý xung đột khi cùng một dữ liệu bị sửa đồng thời ở hai nơi.

So với single-leader trong môi trường đa datacenter, multi-leader thắng ở 3 điểm:
1. **Hiệu năng (Performance):** Mọi lệnh ghi xử lý ngay tại datacenter cục bộ rồi mới replicate bất đồng bộ sang datacenter khác, che giấu hoàn toàn độ trễ mạng liên lục địa khỏi người dùng.
2. **Chịu lỗi sập Datacenter:** Nếu một datacenter mất điện hoàn toàn, datacenter còn lại vẫn tiếp tục hoạt động độc lập và sẽ đồng bộ bù khi datacenter kia hồi phục.
3. **Chịu lỗi mạng liên kết:** Đường truyền giữa các datacenter thường đi qua internet công cộng kém ổn định; sao chép bất đồng bộ giúp hệ thống không bị treo ghi khi đường truyền tạm thời đứt.

> [!warning] Những cạm bẫy khi "cấy ghép" Multi-Leader vào RDBMS
> Nhiều công cụ hỗ trợ multi-leader (như **Tungsten Replicator** cho MySQL, **BDR** cho PostgreSQL, **GoldenGate** cho Oracle) được gắn thêm vào sau này nên có những tương tác rất nguy hiểm với các tính năng sẵn có như **autoincrementing keys**, **triggers** và **integrity constraints** (ràng buộc khóa ngoại/duy nhất). Vì vậy, trừ khi thực sự cần thiết, hãy tránh multi-leader.

### 1.2 Clients hoạt động Offline (Offline Operation)
Các ứng dụng như lịch hẹn (Calendar) trên điện thoại và laptop phải cho phép xem và thêm lịch họp ngay cả khi mất mạng, rồi đồng bộ (*sync*) khi có mạng trở lại. Về mặt kiến trúc, **mỗi thiết bị là một "datacenter" có database cục bộ đóng vai trò Leader**, và quá trình sync là multi-leader replication bất đồng bộ với độ trễ có thể kéo dài hàng giờ hoặc hàng ngày. **CouchDB** được thiết kế chuyên biệt cho mô hình này.

### 1.3 Chỉnh sửa cộng tác thời gian thực (Collaborative Editing)
Các ứng dụng như **Etherpad** hay **Google Docs** cho phép nhiều người cùng gõ vào một tài liệu cùng lúc. Thay đổi lập tức áp dụng vào bản sao cục bộ trên trình duyệt của người dùng rồi replicate bất đồng bộ tới server và những người khác. Nếu muốn không có xung đột, ta phải khóa cả tài liệu (giống single-leader); nhưng để cộng tác mượt mà từng phím gõ (*single keystroke*), ta phải chấp nhận kiến trúc multi-leader và giải quyết xung đột.

---

## 2. Xử lý Xung đột Ghi (Handling Write Conflicts)

Vấn đề lớn nhất của multi-leader là hai Leader có thể sửa cùng một bản ghi tại cùng một thời điểm, tạo ra **write conflict** như minh họa ở Figure 5-7:

![[fig-5-07.png]]
*Figure 5-7: Xung đột ghi gây ra bởi hai Leader cập nhật đồng thời cùng một bản ghi.*

**Giải thích từng bước theo Figure 5-7:**
- Ban đầu trang wiki `id=123` có `title=A`.
- **User 1** gửi `update pages set title = 'B' where id = 123` tới **Leader 1** và nhận `ok` ngay lập tức. Cùng lúc đó, **User 2** gửi `update pages set title = 'C' where id = 123` tới **Leader 2** và cũng nhận `ok`.
- Khi hai Leader gửi bất đồng bộ bản ghi thay đổi cho nhau (`change id=123, old=A, new=B` và `change id=123: old=A, new=C`), cả hai bên đều phát hiện **conflict**: Leader 1 báo không thể đổi từ `A` sang `C` vì title hiện đã là `B`; còn Leader 2 báo không thể đổi từ `A` sang `B` vì title hiện đã là `C`!

*(Lưu ý: Nếu ép phát hiện xung đột đồng bộ — chờ replicate hết mới báo `ok` cho user — bạn sẽ đánh mất lợi ích cốt lõi của multi-leader và chẳng khác gì dùng single-leader).*

### Các chiến lược xử lý xung đột
1. **Tránh xung đột (Conflict Avoidance — Khuyên dùng nhất):** Thiết kế ứng dụng sao cho mọi lệnh ghi cho một bản ghi cụ thể **luôn đi qua cùng một Leader** (ví dụ định tuyến mọi request của một user về đúng "home datacenter" gần họ nhất). Khi đó dưới góc nhìn của mỗi bản ghi, hệ thống hoạt động giống single-leader. *(Chỉ gãy khi datacenter đó sập hoặc user chuyển vùng địa lý).*
2. **Hội tụ về trạng thái nhất quán (Convergent Conflict Resolution):** Trong Figure 5-7, nếu Leader 1 thấy `B -> C` còn Leader 2 thấy `C -> B`, hai bên sẽ giữ giá trị cuối cùng khác nhau — điều không thể chấp nhận! Mọi thuật toán phải đảm bảo **tất cả các replica hội tụ về cùng một giá trị cuối cùng**:
   - Gán cho mỗi lệnh ghi một ID duy nhất (timestamp, UUID, random number) và chọn ID lớn nhất làm người thắng cuộc — nếu dùng timestamp gọi là **Last Write Wins (LWW)**, rất phổ biến nhưng **cực kỳ dễ làm mất dữ liệu** ([[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]).
   - Gán ID duy nhất cho mỗi replica và ưu tiên lệnh ghi từ replica có ID lớn hơn (cũng gây mất dữ liệu).
   - Ghép các giá trị lại với nhau (ví dụ sắp xếp theo bảng chữ cái thành `"B/C"`).
   - Lưu lại toàn bộ thông tin xung đột vào một cấu trúc dữ liệu để code ứng dụng tự xử lý sau (ví dụ hỏi người dùng).
3. **Custom Conflict Resolution Logic (On Write vs. On Read):**
   - **On write:** Ngay khi phát hiện xung đột trong replication log, DB gọi ngay một hàm xử lý nền (ví dụ viết bằng Perl trong Bucardo) — hàm này không thể hỏi người dùng mà phải chạy thật nhanh.
   - **On read:** Khi phát hiện xung đột, toàn bộ các phiên bản xung đột đều được lưu lại; lần đọc tiếp theo sẽ trả về tất cả các phiên bản đó cho ứng dụng tự gộp (hoặc hỏi người dùng) rồi ghi đè lại vào DB (cách **CouchDB** hoạt động). *(Lưu ý: xung đột được xét ở mức từng dòng/document, không phải cả transaction).*
4. **Giải quyết xung đột tự động (Automatic Conflict Resolution):**
   - **CRDTs (*Conflict-free Replicated Datatypes*):** Tập các cấu trúc dữ liệu (sets, maps, ordered lists, counters) có khả năng tự động gộp các sửa đổi đồng thời một cách hợp lý (được triển khai trong **Riak 2.0**).
   - **Mergeable Persistent Data Structures:** Lưu lịch sử tương tự Git và dùng hàm *three-way merge*.
   - **Operational Transformation (OT):** Thuật toán đứng sau **Etherpad** và **Google Docs** để gộp các thao tác sửa chuỗi ký tự đồng thời.

*(Ngoài các xung đột hiển nhiên trên cùng 1 trường, còn có các xung đột tinh vi ở tầng nghiệp vụ — như hai người cùng đặt 1 phòng họp vào cùng khung giờ trên 2 Leader khác nhau — sẽ bàn sâu ở [[Ch07 - Transactions]] và [[Ch12 - The Future of Data Systems]]).*

---

## 3. Multi-Leader Replication Topologies (Cấu trúc liên kết)

Khi có từ 3 Leader trở lên, đường truyền lan tỏa lệnh ghi giữa các Leader được tổ chức theo nhiều cấu trúc liên kết (*topology*) khác nhau như Figure 5-8:

![[fig-5-08.png]]
*Figure 5-8: Ba cấu trúc liên kết (topology) mẫu cho multi-leader replication.*

**Giải thích theo Figure 5-8:**
- **(a) Circular topology:** Mỗi node nhận ghi từ 1 node và chuyển tiếp (cùng các lệnh ghi của chính mình) sang 1 node kế tiếp theo vòng tròn (cấu hình mặc định của MySQL).
- **(b) Star topology:** Một node gốc (root) ở trung tâm chuyển tiếp lệnh ghi tới tất cả các node còn lại (có thể mở rộng thành dạng cây *tree*).
- **(c) All-to-all topology:** Mọi Leader đều gửi trực tiếp lệnh ghi của mình tới tất cả các Leader khác.

Trong mô hình **(a) Circular** và **(b) Star**, một lệnh ghi phải đi qua nhiều node trung gian; để tránh lặp vô tận, mỗi node có một ID duy nhất và gói tin mang theo danh sách ID các node nó đã đi qua (gặp lại ID của mình thì bỏ qua). Tuy nhiên, **nhược điểm lớn của Circular và Star là chỉ cần 1 node sập, luồng sao chép giữa các node khác bị đứt gãy hoàn toàn** cho tới khi sửa xong hoặc cấu hình lại thủ công.

Ngược lại, **(c) All-to-all** chịu lỗi tốt hơn (tránh *single point of failure*), nhưng lại đối mặt với bài toán **đảo lộn thứ tự nhân quả (causality)** do độ trễ mạng khác nhau giữa các đường truyền — minh họa trong Figure 5-9:

![[fig-5-09.png]]
*Figure 5-9: Với multi-leader replication, các lệnh ghi có thể đến sai thứ tự tại một số replica.*

**Giải thích từng bước theo Figure 5-9:**
- **Client A** gửi `insert into data (key, value) values ('x', 1)` tới **Leader 1**. Leader 1 chuyển tiếp `insert... value = 1` sang `Leader 3` (nhanh) và `Leader 2` (chậm hơn).
- Sau khi nhận được bản ghi từ Leader 1, **Client B** gửi `update data set value = value + 1 where key = 'x'` tới **Leader 3**, và Leader 3 phát tiếp `update... value = 2` tới Leader 1 và **Leader 2**.
- Vì đường truyền từ Leader 3 sang Leader 2 nhanh hơn đường truyền từ Leader 1 sang Leader 2, tại vùng tô xám trên **Leader 2**, gói tin `update... value = 2` tới **trước** gói tin `insert... value = 1` (`Dependent update arrives before insert`) — khiến Leader 2 nhận được lệnh cập nhật một dòng chưa hề tồn tại!

Việc gắn timestamp thông thường không giải quyết được lỗi này vì đồng hồ giữa các máy không bao giờ đồng bộ tuyệt đối ([[Ch08 - The Trouble with Distributed Systems]]). Để sắp xếp đúng thứ tự nhân quả, ta phải dùng kỹ thuật **Version Vectors** (xem [[05 - Detecting Concurrent Writes (Happens-Before and Version Vectors)]]). *(Cảnh báo thực tế: nhiều hệ thống multi-leader hiện nay xử lý xung đột rất kém — ví dụ PostgreSQL BDR không đảm bảo thứ tự nhân quả, còn Tungsten Replicator thậm chí không thử phát hiện xung đột).*
