---
tags:
  - ddia
  - foundations
  - data-models
part: "Part I - Foundations of Data Systems"
chapter: "Ch02"
status: seed
aliases:
  - Chapter 2
  - Data Models
related:
  - "[[DDIA - Master Index]]"
  - "[[Ch03 - Storage and Retrieval]]"
  - "[[05 - Specialized Indexes (Clustered, Multi-column, Fuzzy, In-Memory)]]"
---

# Ch02 - Data Models and Query Languages

> [!note] Placeholder (Anchor Note)
> File này được tạo ở trạng thái `seed` làm điểm neo liên kết cho [[Ch03 - Storage and Retrieval]] và các chương sau.

## Các điểm neo quan trọng liên quan đến Chapter 3
- Chương 2 nhìn hệ thống dữ liệu từ góc độ **nhà phát triển ứng dụng (application developer)**: cách biểu diễn dữ liệu (Relational, Document, Graph) và cách truy vấn (SQL, MapReduce, Cypher).
- Chương 3 chuyển góc nhìn sang **bên trong cơ sở dữ liệu (database's point of view)**: các **Storage Engine** lưu trữ dữ liệu trên đĩa/RAM như thế nào và sử dụng cấu trúc **Index** nào (Primary key index, Secondary index cho `user_id` khi thực hiện join trong mô hình quan hệ, v.v.) để tìm lại dữ liệu đó nhanh nhất.
