# Chương 1: Giới thiệu về Kiến trúc Phần mềm

## 1.1 Kiến trúc Phần mềm là gì?

**Kiến trúc phần mềm** (Software Architecture) là cấu trúc cấp cao của một hệ thống phần mềm, bao gồm:
- Các thành phần phần mềm (components)
- Các thuộc tính có thể nhìn thấy từ bên ngoài của các thành phần đó
- Các mối quan hệ giữa các thành phần

### Định nghĩa theo IEEE 1471-2000:
> "The fundamental organization of a system, embodied in its components, their relationships to each other and the environment, and the principles governing its design and evolution."

### Định nghĩa theo Martin Fowler:
> "Architecture is about the important stuff. Whatever that is."

## 1.2 Tại sao Kiến trúc Phần mềm quan trọng?

```
┌─────────────────────────────────────────────────────────────┐
│                    TẦM QUAN TRỌNG                           │
├─────────────────────────────────────────────────────────────┤
│  1. Quản lý độ phức tạp                                     │
│  2. Hỗ trợ giao tiếp giữa các stakeholders                  │
│  3. Cho phép tái sử dụng                                    │
│  4. Giảm rủi ro kỹ thuật                                    │
│  5. Đảm bảo các thuộc tính chất lượng (quality attributes)  │
│  6. Hỗ trợ việc bảo trì và mở rộng                          │
└─────────────────────────────────────────────────────────────┘
```

## 1.3 Architect vs Developer

| Khía cạnh | Developer | Architect |
|-----------|-----------|-----------|
| Tầm nhìn | Chi tiết, từng module | Toàn cảnh hệ thống |
| Quyết định | Technical decisions | Architectural decisions |
| Focus | "How to implement" | "What to build & Why" |
| Scope | Code level | System level |
| Time horizon | Short-term | Long-term |

## 1.4 Các Quality Attributes (Thuộc tính chất lượng)

### Functional Requirements (Yêu cầu chức năng)
- Mô tả **những gì** hệ thống phải làm
- Ví dụ: "Người dùng có thể đăng nhập bằng email"

### Non-Functional Requirements (Yêu cầu phi chức năng)
- Mô tả **cách** hệ thống hoạt động
- Còn gọi là **Quality Attributes**

```
┌──────────────────────────────────────────────────────────────┐
│              QUALITY ATTRIBUTES (ISO 25010)                   │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐    ┌─────────────────┐                  │
│  │  Performance    │    │  Security       │                  │
│  │  (Hiệu năng)    │    │  (Bảo mật)      │                  │
│  └─────────────────┘    └─────────────────┘                  │
│                                                              │
│  ┌─────────────────┐    ┌─────────────────┐                  │
│  │  Availability   │    │  Scalability    │                  │
│  │  (Khả dụng)     │    │  (Mở rộng)      │                  │
│  └─────────────────┘    └─────────────────┘                  │
│                                                              │
│  ┌─────────────────┐    ┌─────────────────┐                  │
│  │  Maintainability│    │  Testability    │                  │
│  │  (Bảo trì)      │    │  (Kiểm thử)     │                  │
│  └─────────────────┘    └─────────────────┘                  │
│                                                              │
│  ┌─────────────────┐    ┌─────────────────┐                  │
│  │  Reliability    │    │  Usability      │                  │
│  │  (Tin cậy)      │    │  (Khả dụng)     │                  │
│  └─────────────────┘    └─────────────────┘                  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Chi tiết các Quality Attributes quan trọng:

#### 1. Performance (Hiệu năng)
- **Throughput**: Số lượng request xử lý trong một đơn vị thời gian
- **Latency**: Thời gian phản hồi cho một request
- **Response time**: Thời gian từ khi gửi request đến khi nhận được response

#### 2. Scalability (Khả năng mở rộng)
```
Vertical Scaling (Scale Up)          Horizontal Scaling (Scale Out)
┌─────────────────────┐              ┌───────┐ ┌───────┐ ┌───────┐
│                     │              │Server │ │Server │ │Server │
│   Bigger Server     │              │   1   │ │   2   │ │   3   │
│   More RAM, CPU     │              └───────┘ └───────┘ └───────┘
│                     │                    ▲       ▲       ▲
└─────────────────────┘                    └───────┴───────┘
                                                   │
                                           ┌───────────────┐
                                           │ Load Balancer │
                                           └───────────────┘
```

#### 3. Availability (Tính khả dụng)
- Được đo bằng "nines" (9s)
- 99.9% = 8.76 giờ downtime/năm
- 99.99% = 52.56 phút downtime/năm
- 99.999% = 5.26 phút downtime/năm

#### 4. Security (Bảo mật)
- Authentication (Xác thực)
- Authorization (Phân quyền)
- Data Encryption (Mã hóa dữ liệu)
- Audit Logging (Ghi log kiểm toán)

## 1.5 Architectural Decision Records (ADR)

ADR là tài liệu ghi lại các quyết định kiến trúc quan trọng.

### Template ADR:

```markdown
# ADR-001: [Tiêu đề quyết định]

## Status
[Proposed | Accepted | Deprecated | Superseded]

## Context
[Mô tả bối cảnh và vấn đề cần giải quyết]

## Decision
[Quyết định được đưa ra]

## Consequences
[Hậu quả tích cực và tiêu cực của quyết định]

## Alternatives Considered
[Các phương án đã xem xét]
```

### Ví dụ ADR thực tế:

```markdown
# ADR-001: Sử dụng PostgreSQL làm Database chính

## Status
Accepted

## Context
Hệ thống cần một database đáng tin cậy để lưu trữ dữ liệu 
người dùng và giao dịch. Yêu cầu ACID compliance và 
hỗ trợ complex queries.

## Decision
Sử dụng PostgreSQL 14+ làm primary database.

## Consequences
### Positive
- ACID compliant
- Hỗ trợ JSON/JSONB cho flexible data
- Cộng đồng lớn, documentation tốt
- Free và open source

### Negative
- Cần expertise để tune performance
- Không horizontal scaling native (cần Citus)

## Alternatives Considered
- MySQL: Ít features hơn PostgreSQL
- MongoDB: Không ACID compliance đầy đủ
- SQL Server: License cost cao
```

## 1.6 Trade-offs trong Kiến trúc

Không có "silver bullet" - mọi quyết định đều có trade-off.

```
                    CAP Theorem (Distributed Systems)
                    
                           Consistency
                               /\
                              /  \
                             /    \
                            /      \
                           /   CP   \
                          /          \
                         /            \
                        /______________\
                       /        |       \
                      /    CA   |   AP   \
                     /__________|_________\
               Availability         Partition Tolerance

CA: Traditional RDBMS (single node)
CP: MongoDB, HBase, Redis (when configured for consistency)
AP: Cassandra, CouchDB, DynamoDB
```

## 1.7 Câu hỏi ôn tập

1. Định nghĩa kiến trúc phần mềm theo IEEE 1471-2000?
2. Phân biệt giữa Functional và Non-Functional Requirements?
3. Liệt kê 5 Quality Attributes quan trọng nhất?
4. CAP Theorem là gì? Giải thích 3 thuộc tính?
5. ADR dùng để làm gì?

---
**Tiếp theo**: [Chương 2: Nguyên tắc thiết kế](./02-design-principles.md)
