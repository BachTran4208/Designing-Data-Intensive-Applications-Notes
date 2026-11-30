---
tags:
  - ddia
  - system-design
part: "Part I - Foundations of Data Systems"
chapter: "Ch00"
status: seed # seed | in-progress | complete
aliases: []
related: []
---

# {{title}}

> [!important] Core Principle (Nguyên lý cốt lõi)
> *Tóm tắt ngắn gọn nguyên lý kỹ thuật hoặc đánh đổi (trade-off) quan trọng nhất của chủ đề này.*

---

## 1. Bối cảnh & Bài toán (Context & Problem)
- Tại sao kỹ thuật/cấu trúc dữ liệu này ra đời?
- Nó giải quyết điểm nghẽn nào của các tiếp cận trước đó?

## 2. Cơ chế hoạt động (How It Works)
- Mô tả chi tiết luồng Read / Write / Delete / Recovery.
- Chèn sơ đồ `mermaid` nếu có luồng xử lý hoặc cấu trúc dữ liệu phức tạp.

## 3. Phân tích Trade-offs & Bottlenecks
> [!warning] Performance Bottleneck (Điểm nghẽn hiệu năng)
> *Chỉ ra các tình huống thực tế gây suy giảm hiệu năng (tail latency, write amplification, compaction stall, lock contention...).*

## 4. Liên hệ thực tế & Hệ thống tiêu biểu
- Các hệ thống sử dụng cơ chế này trong thực tế (ví dụ: RocksDB, PostgreSQL, InnoDB, Cassandra...).

## 5. Câu hỏi ôn tập / Liên kết mở rộng
- Liên kết tới các chương khác: [[DDIA - Master Index]]
