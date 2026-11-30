---
tags:
  - ddia
  - moc
  - system-design
part: "All Parts"
chapter: "Master Index"
status: in-progress
aliases:
  - DDIA MOC
  - Designing Data-Intensive Applications
related:
  - "[[Ch03 - Storage and Retrieval]]"
---

# Designing Data-Intensive Applications (DDIA) — Master Index

> [!important] Mục tiêu của Vault
> Hệ thống hóa toàn bộ kiến thức cốt lõi về **Distributed Systems** & **Data Engineering** từ cuốn *Designing Data-Intensive Applications* (Martin Kleppmann), tập trung vào cơ chế nội tại (internals), đánh đổi kiến trúc (architectural trade-offs) và liên hệ thực tế sản xuất.

---

## Part I. Foundations of Data Systems
*Xây dựng nền tảng cho một hệ thống dữ liệu đơn lẻ hoặc phân tán: độ tin cậy, mô hình dữ liệu, lưu trữ và mã hóa.*

- **Chapter 1:** [[Ch01 - Reliable, Scalable, Maintainable]] — *Reliability, Scalability (Tail Latency, Percentiles), Maintainability* (`status: seed`)
- **Chapter 2:** [[Ch02 - Data Models and Query Languages]] — *Relational vs. Document, Graph Models, Declarative vs. Imperative* (`status: seed`)
- **Chapter 3:** [[Ch03 - Storage and Retrieval]] — *Log-Structured (LSM-Trees) vs. Page-Oriented (B-Trees), OLTP vs. OLAP, Columnar Storage* (`status: complete`)
- **Chapter 4:** [[Ch04 - Encoding and Evolution]] — *Binary Formats (Thrift, Protobuf, Avro), Schema Evolution, Modes of Dataflow* (`status: complete`)

---

## Part II. Distributed Data
*Mở rộng dữ liệu trên nhiều máy (shared-nothing): sao chép, phân mảnh, giao dịch và các bài toán đồng thuận.*

- **Chapter 5:** [[Ch05 - Replication]] — *Leader-Follower, Multi-Leader, Leaderless (Dynamo-style), Replication Lag* (`status: complete`)
- **Chapter 6:** [[Ch06 - Partitioning]] — *Key-Range vs. Hash Partitioning, Hot Spots, Secondary Indexes, Rebalancing* (`status: complete`)
- **Chapter 7:** [[Ch07 - Transactions]] — *ACID, Weak Isolation Levels (Read Committed, Snapshot Isolation), Serializability (2PL, SSI)* (`status: complete`)
- **Chapter 8:** [[Ch08 - The Trouble with Distributed Systems]] — *Partial Failures, Unreliable Networks, Clock Skew, Process Pauses* (`status: complete`)
- **Chapter 9:** [[Ch09 - Consistency and Consensus]] — *Linearizability, Lamport Timestamps, Total Order Broadcast, Raft/Paxos, 2PC* (`status: complete`)

---

## Part III. Derived Data
*Tích hợp nhiều hệ thống dữ liệu khác nhau thông qua xử lý lô và xử lý luồng.*

- **Chapter 10:** [[Ch10 - Batch Processing]] — *Unix Philosophy, MapReduce, Dataflow Engines (Spark, Flink), Join Algorithms* (`status: seed`)
- **Chapter 11:** [[Ch11 - Stream Processing]] — *Event Streams, Messaging Systems (Kafka), CDC, Event Sourcing, Stream Joins* (`status: seed`)
- **Chapter 12:** [[Ch12 - The Future of Data Systems]] — *Data Integration, Unbundling Databases, Correctness & End-to-End Arguments* (`status: seed`)

---

## Quy ước trạng thái ghi chú
- `seed`: Placeholder hoặc mới khởi tạo khung sườn.
- `in-progress`: Đang trong quá trình đọc và hoàn thiện các note con.
- `complete`: Đã hoàn thiện đầy đủ nội dung, sơ đồ và liên kết chéo.
