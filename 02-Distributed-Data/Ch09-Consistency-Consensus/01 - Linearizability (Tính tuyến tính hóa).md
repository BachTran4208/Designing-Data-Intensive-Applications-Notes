---
tags:
  - ddia
  - distributed-data
  - consistency
  - linearizability
  - serializability
part: "Part II - Distributed Data"
chapter: "Ch09"
status: complete
aliases:
  - Linearizability
  - Atomic Consistency
  - Strong Consistency
  - Strict Serializability
  - Eventual Consistency
related:
  - "[[Ch09 - Consistency and Consensus]]"
  - "[[02 - Relying on, Implementing, and the Cost of Linearizability]]"
  - "[[03 - Ordering Guarantees, Causality, and Lamport Timestamps]]"
  - "[[02 - Problems with Replication Lag]]"
  - "[[Ch07 - Transactions]]"
---

# 01 - Linearizability (Tính tuyến tính hóa)

> [!important] Core Principle (Nguyên lý cốt lõi)
> **Linearizability** (tính tuyến tính hóa — còn gọi là *atomic consistency*, *strong consistency*, *immediate consistency*, hay *external consistency*) là một **cam kết về độ mới của dữ liệu (recency guarantee)** trên từng đối tượng đơn lẻ (*register*): nó tạo ra ảo giác rằng **chỉ có duy nhất một bản sao dữ liệu** và mọi thao tác đọc/ghi trên đó đều diễn ra một cách nguyên tử (*atomic*). Ngay khi một client ghi thành công một giá trị mới, mọi thao tác đọc bắt đầu sau thời điểm đó từ bất kỳ client nào đều **bắt buộc phải thấy giá trị mới nhất** đó.

---

## 1. Bối cảnh: Từ Eventual Consistency đến nhu cầu Linearizability

Trong [[Ch05 - Replication]], ta đã thấy rằng ở một cơ sở dữ liệu có sao chép (*replicated database*), nếu hỏi hai replica khác nhau cùng một lúc, ta có thể nhận được hai câu trả lời khác nhau do độ trễ sao chép (*replication lag*), bất kể hệ thống dùng single-leader, multi-leader hay leaderless replication.

Hầu hết các cơ sở dữ liệu phân tán chỉ cung cấp mức tối thiểu là **Eventual Consistency** (tính nhất quán cuối cùng — hay gọi chính xác hơn là **convergence** / sự hội tụ): nếu bạn ngừng ghi và đợi một khoảng thời gian không xác định, cuối cùng mọi bản sao sẽ hội tụ về cùng một giá trị. Tuy nhiên, đây là một cam kết **rất yếu**:
- Nó không nói trước *bao lâu* thì các replica mới hội tụ. Trước khi hội tụ, lệnh đọc có thể trả về bất cứ thứ gì (dữ liệu cũ hoặc không có gì).
- Khác hoàn toàn với biến trong chương trình đơn luồng (*single-threaded program*): một database trông có vẻ giống biến có thể đọc/ghi, nhưng ngữ nghĩa (*semantics*) phức tạp hơn nhiều. Lỗi do eventual consistency rất khó phát hiện qua kiểm thử thông thường vì chỉ bộc lộ khi có sự cố mạng hoặc độ đồng thời cao (*high concurrency*).

**Linearizability** ra đời để khôi phục sự đơn giản đó: dù phía sau có nhiều replica, ứng dụng có thể coi hệ thống như chỉ có **một bản sao duy nhất**.

### Ví dụ World Cup 2014 (Figure 9-1): Vi phạm Linearizability
Hãy xét một trang web cập nhật tỷ số thể thao không có tính linearizability trong trận chung kết World Cup 2014 giữa Đức và Argentina:

![[fig-9-01.png]]
*Figure 9-1: Hệ thống này không có tính tuyến tính hóa (nonlinearizable), khiến hai người hâm mộ bóng đá bị bối rối.*

**Guided Walkthrough (Figure 9-1):**
1. **Referee** gửi lệnh ghi `insert into final_scores (player1, score1, player2, score2) values('Germany', 1, 'Argentina', 0)` tới **Leader** và nhận lại `ok`.
2. **Leader** đẩy lệnh `insert...` sang **Follower 1** (nhanh) và **Follower 2** (chậm hơn nhiều do replication lag).
3. **Alice** ngồi cùng phòng với Bob, gửi `select * from final_scores` tới **Follower 1** (đã cập nhật) và reo lên: *"Hey, Germany has won the World Cup!"*.
4. Ngay sau khi nghe Alice nói, **Bob** bấm tải lại trang trên điện thoại. Lệnh `select * from final_scores` của Bob rơi vào **Follower 2** (chưa nhận được `insert...` từ Leader), nên Bob phản hồi: *"Really? The website says they're still playing."*

Nếu Alice và Bob bấm tải lại trang cùng một lúc, kết quả khác nhau có thể chấp nhận được vì không rõ server xử lý lệnh nào trước. Nhưng ở đây **Bob chắc chắn đã bắt đầu truy vấn sau khi nghe Alice công bố kết quả**, nên theo trực giác, kết quả của Bob phải mới ít nhất bằng kết quả của Alice. Việc Bob đọc phải dữ liệu cũ là một **vi phạm linearizability**.

---

## 2. Định nghĩa chính xác: Điều gì làm nên một hệ thống Linearizable?

Trong tài liệu hệ thống phân tán, một đối tượng đơn lẻ được đọc/ghi (như một key trong key-value store, một row trong RDBMS, hay một document trong document DB) được gọi là một **register**.

Ta ký hiệu hai thao tác cơ bản trên register `x`:
- `read(x) => v`: client yêu cầu đọc `x` và nhận được giá trị `v`.
- `write(x, v) => r`: client yêu cầu gán `x = v` và nhận phản hồi `r` (`ok` hoặc `error`).

Xét Figure 9-2 minh họa 3 client truy cập đồng thời một register `x` (ban đầu `x = 0`):

![[fig-9-02.png]]
*Figure 9-2: Nếu một lệnh đọc (read) diễn ra đồng thời (concurrent) với một lệnh ghi (write), nó có thể trả về giá trị cũ hoặc giá trị mới.*

**Guided Walkthrough (Figure 9-2):**
- Mỗi thanh ngang biểu diễn khoảng thời gian từ lúc client gửi request đến lúc nhận response. Do độ trễ mạng biến thiên, client chỉ biết thao tác được xử lý tại một thời điểm nào đó nằm trong thanh ngang đó. *(Lưu ý: sơ đồ giả định có đồng hồ toàn cục trên trục ngang để phân tích, dù thuật toán thực tế không truy cập được đồng hồ này).*
- **Client A** thực hiện `read(x) => 0` kết thúc trước khi `write(x, 1)` của **Client C** bắt đầu $\rightarrow$ chắc chắn trả về `0`.
- **Client A** thực hiện `read(x) => 1` bắt đầu sau khi `write(x, 1) => ok` của **Client C** đã kết thúc $\rightarrow$ bắt buộc phải trả về `1`.
- Các lệnh đọc nằm chồng lấn thời gian với `write(x, 1)` (lệnh đọc thứ hai của Client A và hai lệnh đọc của **Client B**) đều ghi `read(x) => 0 or 1`, vì ta chưa biết tại thời điểm database xử lý lệnh đọc thì `write` đã có hiệu lực hay chưa.

Tuy nhiên, điều kiện ở Figure 9-2 mới chỉ mô tả một *regular register*: nếu đọc đồng thời cứ lúc trả về `0`, lúc trả về `1` lộn xộn thì chưa giống "một bản sao duy nhất". Linearizability đòi hỏi thêm một ràng buộc chặt chẽ hơn như ở Figure 9-3:

![[fig-9-03.png]]
*Figure 9-3: Sau khi bất kỳ một lệnh đọc nào đã trả về giá trị mới, mọi lệnh đọc tiếp theo (trên cùng client hoặc client khác) cũng bắt buộc phải trả về giá trị mới đó.*

**Guided Walkthrough (Figure 9-3):**
- Phải tồn tại một điểm thời gian duy nhất (nằm giữa lúc bắt đầu và kết thúc của `write(x, 1)`) mà tại đó giá trị của `x` **lật nguyên tử (atomically flips)** từ `0` sang `1`.
- Trong hình, lệnh đọc thứ hai của **Client A** đã trả về `1` (`read(x) => 1`). Mũi tên nối từ kết thúc lệnh đọc này sang đầu lệnh đọc thứ hai của **Client B** biểu thị sự phụ thuộc thời gian: vì lệnh đọc của B bắt đầu *sau khi* lệnh đọc của A kết thúc, nó bắt buộc phải trả về `1` (`read(x) => 1`), ngay cả khi `write(x, 1)` của **Client C** lúc đó vẫn chưa nhận được phản hồi `ok`.

### Trực quan hóa điểm thực thi nguyên tử với Compare-and-Set (Figure 9-4)
Ta bổ sung thêm thao tác thứ ba:
- `cas(x, v_old, v_new) => r`: **atomic compare-and-set** — nếu `x == v_old` thì gán `x = v_new` và trả về `ok`; nếu `x != v_old` thì giữ nguyên `x` và trả về `error`.

![[fig-9-04.png]]
*Figure 9-4: Trực quan hóa các điểm thời gian mà tại đó các lệnh đọc và ghi dường như đã có hiệu lực. Lệnh đọc cuối cùng của B không có tính linearizable.*

**Guided Walkthrough (Figure 9-4):**
- Trên mỗi thanh thao tác có một **vạch dọc đậm** đánh dấu thời điểm thao tác được thực thi nguyên tử trên **Database** (trục thời gian ở đáy với các mốc: `x=0`, `x=1`, `read`, `read`, `x=2`, `read`, `read`, `x=4`, `read`, `read`).
- Yêu cầu của linearizability là đường nối các vạch dọc theo trình tự thực thi hợp lệ phải **luôn đi tiến về phía trước theo thời gian (từ trái sang phải), không bao giờ đi giật lùi**.
- Các chi tiết đáng chú ý trong hình:
  1. **Client B** gửi `read(x)` trước, **Client D** gửi `write(x, 0)` sau, **Client A** gửi `write(x, 1)` sau nữa — nhưng DB lại xử lý theo thứ tự `x=0` (D) $\rightarrow$ `x=1` (A) $\rightarrow$ `read` (B trả về `1`). Điều này **hoàn toàn hợp lệ** vì cả ba thao tác diễn ra đồng thời (concurrent); gói tin `read(x)` của B có thể bị trễ mạng nhẹ.
  2. **Client B** nhận được `1` *trước khi* **Client A** nhận được `ok` cho `write(x, 1)`. Điều này cũng **hợp lệ** (phản hồi `ok` tới A bị trễ mạng).
  3. Không có transaction isolation ở đây: **Client C** đọc `1` rồi đọc `2` vì xen giữa là `cas(x, 1, 2) => ok` của B. Trong khi đó `cas(x, 0, 3) => error` của **Client D** thất bại vì tại điểm thực thi, `x` đã là `2`.
  4. **Lệnh đọc cuối cùng của Client B (thanh màu xám có dấu chấm than):** Dù diễn ra đồng thời với `cas(x, 2, 4) => ok` của C, nhưng **Client A** đã thực hiện `read(x) => 4` *trước khi* lệnh đọc của B bắt đầu. Nếu đường nối đi từ `read(x) => 4` của A sang `read(x) => 2` của B, nó đòi hỏi B đọc giá trị `2` sau khi A đã đọc `4` — **vi phạm linearizability**!

*(Ghi chú thực tế: Có thể kiểm chứng tính linearizability bằng cách ghi lại timestamp mọi request/response và kiểm tra xem có sắp xếp được thành một thứ tự tuần tự hợp lệ không, nhưng chi phí tính toán rất cao — đây là kỹ thuật mà công cụ kiểm thử **Jepsen / Knossos** sử dụng).*

---

## 3. Linearizability vs. Serializability

> [!warning] Phân biệt hai khái niệm dễ gây nhầm lẫn
> Cả hai từ đều nghe giống "có thể sắp xếp theo một thứ tự tuần tự", nhưng chúng giải quyết hai bài toán hoàn toàn khác nhau:

| Tiêu chí | **Serializability** ([[Ch07 - Transactions]]) | **Linearizability** (Chương 9) |
|---|---|---|
| **Bản chất** | Thuộc tính **cô lập (isolation)** của **multi-object transactions** (đọc/ghi nhiều rows, documents, records). | Cam kết về **độ mới (recency guarantee)** trên **một đối tượng đơn lẻ (single register)**. |
| **Quy tắc thứ tự** | Đảm bảo các transaction cho kết quả như thể chạy nối tiếp theo *một* thứ tự nào đó — **thứ tự đó không nhất thiết phải khớp với thời gian thực tế** mà transaction được chạy. | Mọi thao tác phải xếp trên một dòng thời gian duy nhất khớp với **thời gian thực (real-time recency)**. |
| **Chống race conditions** | Ngăn chặn các dị thường đa đối tượng như **Write Skew** và **Phantoms**. | **Không** nhóm các thao tác thành transaction nên **không** ngăn được write skew (trừ khi dùng *materializing conflicts*). |

- **Strict Serializability (hay Strong-1SR / Strong One-Copy Serializability):** Hệ thống đạt được **cả** Serializability lẫn Linearizability.
  - Các cài đặt dựa trên **Two-Phase Locking (2PL)** hoặc **Actual Serial Execution** thường có tính linearizable.
  - Ngược lại, **Serializable Snapshot Isolation (SSI)** **không linearizable**: theo thiết kế, SSI đọc từ một *consistent snapshot* để tránh lock contention giữa reader và writer, mà bản chất của snapshot là *không bao gồm* các lệnh ghi mới hơn thời điểm chụp snapshot.

---

## 4. Liên kết mở rộng
- Tiếp theo: [[02 - Relying on, Implementing, and the Cost of Linearizability]] — Khi nào ứng dụng thực sự cần linearizability, cách cài đặt trên các mô hình replication, và cái giá phải trả (định lý CAP & độ trễ mạng).
- Liên quan: [[Ch07 - Transactions]], [[02 - Problems with Replication Lag]], [[DDIA - Master Index]].
