---
tags:
  - ddia
  - distributed-data
  - consensus
  - raft
  - paxos
  - zab
  - zookeeper
  - etcd
part: "Part II - Distributed Data"
chapter: "Ch09"
status: complete
aliases:
  - Fault-Tolerant Consensus
  - Raft
  - Paxos
  - Zab
  - ZooKeeper
  - etcd
  - Epoch Numbering
related:
  - "[[Ch09 - Consistency and Consensus]]"
  - "[[04 - Total Order Broadcast and Distributed Transactions (2PC)]]"
  - "[[01 - Leaders and Followers (Single-Leader Replication)]]"
  - "[[Ch08 - The Trouble with Distributed Systems]]"
---

# 05 - Fault-Tolerant Consensus and Coordination Services

> [!important] Core Principle (Nguyên lý cốt lõi)
> Khác với 2PC (phụ thuộc một Coordinator duy nhất và đòi hỏi 100% node đồng ý), các thuật toán **Fault-Tolerant Consensus** (như **Paxos, Raft, Zab, Viewstamped Replication**) trực tiếp hiện thực hóa **Total Order Broadcast** và chỉ cần **đa số quá bán (majority quorum)** để tiến triển. Chúng phá vỡ vòng luẩn quẩn "cần leader để bầu leader" bằng cơ chế **Epoch Numbering** tăng dần và **hai vòng bỏ phiếu có quorum giao nhau**. Trong thực tế, thay vì tự viết consensus, hệ thống lớn thường "thuê ngoài" (*outsource*) bài toán điều phối cho **ZooKeeper**, **etcd**, hoặc **Consul**.

---

## 1. Định nghĩa bài toán Fault-Tolerant Consensus

Một thuật toán **Consensus** (đồng thuận) cho phép các node đề xuất giá trị (*propose*) và cùng chốt trên một giá trị duy nhất (*decide*), thỏa mãn 4 thuộc tính:
1. **Uniform agreement (Nhất trí đồng nhất — Safety):** Không có hai node nào quyết định hai giá trị khác nhau.
2. **Integrity (Toàn vẹn — Safety):** Không node nào quyết định hai lần (đã chốt là không đổi).
3. **Validity (Hợp lệ — Safety):** Nếu một node quyết định giá trị `v`, thì `v` phải từng được một node nào đó đề xuất (loại trừ giải pháp tầm thường như luôn trả về `null`).
4. **Termination (Kết thúc — Liveness):** Mọi node không bị crash cuối cùng đều phải ra được quyết định (không được treo vĩnh viễn khi có node khác chết — thuộc tính mà **2PC không thỏa mãn**).

### Giới hạn chịu lỗi & Quorum đa số
- Để đảm bảo **Termination**, thuật toán consensus bắt buộc phải có **đa số quá bán (strict majority)** các node còn sống và liên lạc được: cần tối thiểu **3 nodes** để chịu được 1 node sập (2/3 là đa số), hoặc **5 nodes** để chịu được 2 node sập (3/5 là đa số).
- Nếu quá nửa số node chết hoặc bị cô lập mạng, hệ thống sẽ ngừng nhận quyết định mới (mất liveness), nhưng **3 thuộc tính safety vẫn được bảo vệ tuyệt đối** — không bao giờ sinh ra quyết định sai lệch.
- Các thuật toán này mặc định không chống **Byzantine faults** (node nói dối/gửi tin mâu thuẫn); nếu muốn chịu Byzantine faults thì cần ít hơn $1/3$ số node bị lỗi.

---

## 2. Consensus Algorithms, Total Order Broadcast & Epoch Numbering

Các thuật toán đồng thuận chịu lỗi nổi tiếng nhất gồm: **Viewstamped Replication (VSR)**, **Paxos** (và *Multi-Paxos*), **Raft**, và **Zab** (dùng trong ZooKeeper). Thay vì chỉ đồng thuận trên một giá trị đơn lẻ, chúng đồng thuận trên **một chuỗi giá trị** — tức là hiện thực hóa trực tiếp **Total Order Broadcast** (tương đương chạy nhiều vòng consensus liên tiếp, mỗi vòng chốt một tin nhắn theo thứ tự).

### Phá vỡ nghịch lý "Con gà và quả trứng" với Leader
Ở [[01 - Leaders and Followers (Single-Leader Replication)]], ta biết single-leader replication giống total order broadcast, nhưng nếu leader chết mà muốn bầu leader mới tự động (tránh split brain), ta lại cần consensus để bầu leader! Vậy làm sao bầu được leader bằng thuật toán vốn dĩ dùng leader?

Câu trả lời nằm ở **Epoch Numbering** (gọi là *ballot number* trong Paxos, *view number* trong VSR, và *term number* trong Raft):
- Hệ thống không đảm bảo chỉ có 1 leader duy nhất trong suốt lịch sử, mà chỉ đảm bảo **trong mỗi epoch chỉ có tối đa 1 leader duy nhất**.
- Mỗi khi nghi ngờ leader hiện tại chết, một cuộc bầu cử mới bắt đầu với **epoch number tăng lên** (tạo thành thứ tự toàn phần tăng đơn điệu). Nếu có xung đột giữa hai leader ở hai epoch khác nhau (do leader cũ chưa thực sự chết), **leader có epoch cao hơn luôn thắng**.
- Trước khi quyết định bất kỳ giá trị nào, leader phải trải qua **2 vòng bỏ phiếu** với quorum (thường là đa số):
  1. Vòng 1: Bầu chọn leader cho epoch mới.
  2. Vòng 2: Bỏ phiếu chấp thuận đề xuất của leader (một node chỉ bỏ phiếu thuận nếu nó **chưa từng thấy** leader nào có epoch cao hơn).
- Vì hai quorum đa số **bắt buộc phải giao nhau (overlap)** ở ít nhất 1 node, nếu vòng 2 không phát hiện ra epoch nào cao hơn, leader chắc chắn chưa bị phế truất và có thể chốt quyết định an toàn. (Ngoài ra, các thuật toán này còn có quy trình phục hồi đồng bộ trạng thái khi bầu leader mới — điểm mà 2PC thiếu).

> [!warning] Những hạn chế của thuật toán Consensus
> - **Chi phí hiệu năng:** Bỏ phiếu trước khi chốt là một dạng *synchronous replication* (chậm hơn asynchronous replication).
> - **Yêu cầu đa số nghiêm ngặt:** Chỉ nửa mạng có đa số mới chạy được khi chia cắt mạng.
> - **Static membership:** Đa số giả định tập node tham gia bỏ phiếu là cố định; thêm/bớt node động (*dynamic membership*) phức tạp và nhiều rủi ro hơn.
> - **Nhạy cảm với độ trễ mạng & Timeout:** Trên mạng WAN/multi-datacenter có độ trễ biến thiên, timeout dễ kích hoạt bầu lại leader liên tục làm hệ thống mất hết thời gian bầu cử thay vì xử lý việc. Thậm chí **Raft** có edge case xấu: nếu chỉ 1 liên kết mạng bị chập chờn liên tục, quyền leader có thể nảy qua lại giữa 2 node khiến hệ thống không tiến triển được.

---

## 3. Membership and Coordination Services (ZooKeeper, etcd, Consul)

Các dự án như **Apache ZooKeeper** (mô phỏng theo **Google Chubby**), **etcd**, hay **Consul** thường được gọi là "distributed key-value store", nhưng chúng **không** phải database đa năng: chúng được thiết kế để lưu **lượng dữ liệu rất nhỏ nằm gọn trong RAM** (có ghi đĩa để bền vững) và thay đổi chậm (ví dụ *"node 10.1.1.23 là leader của partition 7"* — thay đổi theo phút/giờ, không phải hàng triệu lần/giây như trạng thái ứng dụng; nếu cần replicate log dữ liệu ứng dụng có thể dùng **Apache BookKeeper**).

Các hệ thống lớn như **HBase, Hadoop YARN, OpenStack Nova, Apache Kafka** đều dùng ZooKeeper chạy ngầm nhờ sự kết hợp của **4 tính năng cốt lõi**:
1. **Linearizable atomic operations:** Dùng atomic `compare-and-set` để tạo distributed locks (thường dạng *lease* có thời hạn hết hạn nếu client chết).
2. **Total ordering of operations:** Mọi thao tác đều có mã giao dịch tăng đơn điệu (`zxid` và `cversion` trong ZooKeeper), dùng trực tiếp làm **fencing tokens** chống process pause ([[Ch08 - The Trouble with Distributed Systems]]).
3. **Failure detection:** Client giữ session dài hạn kèm *heartbeat* với ZooKeeper. Nếu mất heartbeat quá *session timeout*, ZooKeeper tuyên bố session chết và tự động xóa các **ephemeral nodes** (nhả mọi lock mà session đó đang giữ).
4. **Change notifications (Watches):** Client có thể đăng ký theo dõi sự thay đổi (node mới vào cụm, leader cũ chết) thay vì phải *polling* liên tục.

### Các bài toán ứng dụng thực tế
- **Allocating work to nodes (Phân công việc & Rebalancing):** Bầu leader cho single-leader DB hoặc job scheduler; phân bổ partition cho các node khi scale out hoặc khi có node chết. Thư viện **Apache Curator** giúp bọc các pattern phức tạp này trên ZooKeeper API.
- **"Thuê ngoài" Consensus (Outsourcing):** Một ứng dụng chạy trên hàng nghìn node không thể chạy bỏ phiếu đa số trên cả nghìn node được. Thay vào đó, **ZooKeeper chạy trên cụm cố định 3 hoặc 5 node** để làm trọng tài đồng thuận cho hàng nghìn client bên ngoài.
- **Service Discovery:** Tìm IP của service trong môi trường cloud VM biến động liên tục. Dù bản thân service discovery không nhất thiết cần consensus (như **DNS** chấp nhận cache hơi cũ để ưu tiên availability), nhưng nếu consensus service đã biết rõ ai là leader thì dùng nó làm service registry (kèm các **read-only caching replicas** không tham gia bỏ phiếu để phục vụ đọc nhanh) là rất hợp lý.
- **Membership Services:** Kết hợp *failure detector* (timeout) với *consensus* để toàn cụm nhất trí danh sách các node đang được coi là "còn sống" (tránh việc các node có góc nhìn khác nhau về thành viên cụm khi chọn node có ID nhỏ nhất làm leader).

---

## 4. Liên kết mở rộng
- Quay lại MOC: [[Ch09 - Consistency and Consensus]]
- Liên quan: [[04 - Total Order Broadcast and Distributed Transactions (2PC)]], [[01 - Leaders and Followers (Single-Leader Replication)]], [[Ch08 - The Trouble with Distributed Systems]].
