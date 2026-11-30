---
tags:
  - ddia
  - foundations
  - reliability
  - scalability
part: "Part I - Foundations of Data Systems"
chapter: "Ch01"
status: seed
aliases:
  - Chapter 1
  - Tail Latency
  - Percentiles
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[04 - LSM-Trees vs B-Trees Trade-offs]]"
---

# Ch01 - Reliable, Scalable, Maintainable Applications

> [!note] Placeholder (Anchor Note)
> File này được tạo ở trạng thái `seed` làm điểm neo liên kết cho [[Ch03 - Storage and Retrieval]] và các chương sau.

## Các điểm neo quan trọng liên quan đến Chapter 3
- **Describing Performance & Tail Latency (Percentiles: p50, p95, p99, p999):**
  - Độ trễ trung bình (mean/average) che giấu các điểm bất thường. Trong thực tế, các hệ thống quan tâm đến **tail latency** (ví dụ p99).
  - Trong [[04 - LSM-Trees vs B-Trees Trade-offs]], hiện tượng **compaction stall** của LSM-Trees thường không làm giảm throughput trung bình nhưng lại khiến **p99 / p999 tail latency** tăng vọt đột biến so với B-Trees.
- **Reliability (Hardware faults, Software errors, Human errors):**
  - Liên quan đến cơ chế chịu lỗi (crash recovery) thông qua **Write-Ahead Log (WAL)** và **checksums** ở tầng Storage Engine ([[01 - Hash Indexes and Bitcask]], [[03 - B-Trees and Write-Ahead Log]]).
