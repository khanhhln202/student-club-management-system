# Chương 4: Tổng quan về UML

## 4.1 UML là gì?

**UML (Unified Modeling Language)** là ngôn ngữ mô hình hóa trực quan chuẩn để:
- Mô hình hóa cấu trúc và hành vi của hệ thống phần mềm
- Giao tiếp giữa các stakeholders (developers, architects, business analysts)
- Tài liệu hóa thiết kế hệ thống

### Lịch sử UML

```
1990s: Ba phương pháp OO phổ biến
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Booch Method   │  │  OMT (Rumbaugh) │  │ OOSE (Jacobson) │
│   Grady Booch   │  │  James Rumbaugh │  │ Ivar Jacobson   │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   UML 1.0       │  1997: Rational Software
                    │   (Unified)     │        OMG Standard
                    └────────┬────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │   UML 2.5.1     │  Current version
                    │   (2017)        │
                    └─────────────────┘
```

## 4.2 Các loại UML Diagrams

UML 2.5 định nghĩa **14 loại diagrams**, chia thành 2 nhóm chính:

```
                            UML Diagrams
                                 │
            ┌────────────────────┴────────────────────┐
            │                                         │
     Structure Diagrams                        Behavior Diagrams
     (Cấu trúc tĩnh)                          (Hành vi động)
            │                                         │
   ┌────────┼────────┐                    ┌──────────┼──────────┐
   │        │        │                    │          │          │
   ▼        ▼        ▼                    ▼          ▼          ▼
┌──────┐ ┌──────┐ ┌──────┐           ┌──────┐  ┌──────┐  ┌──────┐
│Class │ │Object│ │Compo-│           │Use   │  │State │  │Acti- │
│      │ │      │ │nent  │           │Case  │  │Machine│  │vity  │
└──────┘ └──────┘ └──────┘           └──────┘  └──────┘  └──────┘
┌──────┐ ┌──────┐ ┌──────┐           ┌──────┐  ┌──────┐
│Pack- │ │Deploy│ │Profile│           │Sequ- │  │Commu-│
│age   │ │ment  │ │      │           │ence  │  │nica- │
└──────┘ └──────┘ └──────┘           └──────┘  │tion  │
                                               └──────┘
         ┌──────┐                    ┌──────┐  ┌──────┐
         │Compo-│                    │Timing│  │Inter-│
         │site  │                    │      │  │action│
         │Struct│                    └──────┘  │Over- │
         └──────┘                              │view  │
                                               └──────┘
```

### Structure Diagrams (Diagrams Cấu trúc)

| Diagram | Mục đích | Sử dụng khi |
|---------|----------|-------------|
| **Class Diagram** | Mô tả classes và relationships | Thiết kế domain model |
| **Object Diagram** | Instance của class diagram | Debug, ví dụ cụ thể |
| **Component Diagram** | Các components và dependencies | Thiết kế high-level |
| **Package Diagram** | Tổ chức code thành packages | Cấu trúc project |
| **Deployment Diagram** | Cấu hình hardware/software | Thiết kế infrastructure |
| **Composite Structure** | Cấu trúc bên trong class | Chi tiết internal |
| **Profile Diagram** | Mở rộng UML | Tùy chỉnh UML |

### Behavior Diagrams (Diagrams Hành vi)

| Diagram | Mục đích | Sử dụng khi |
|---------|----------|-------------|
| **Use Case Diagram** | Chức năng từ góc nhìn user | Phân tích requirements |
| **Activity Diagram** | Workflow, business process | Mô tả quy trình |
| **State Machine Diagram** | Trạng thái của object | Object có nhiều states |
| **Sequence Diagram** | Tương tác theo thời gian | Chi tiết một scenario |
| **Communication Diagram** | Tương tác giữa objects | Focus vào relationships |
| **Timing Diagram** | Thay đổi theo thời gian | Real-time systems |
| **Interaction Overview** | Kết hợp các interactions | Tổng quan flow |

## 4.3 Các Diagrams quan trọng nhất

### Top 6 diagrams thường dùng nhất:

```
┌─────────────────────────────────────────────────────────────────┐
│                    MOST COMMONLY USED                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   1. Use Case Diagram      - Requirements analysis              │
│   2. Class Diagram         - Domain modeling, detailed design   │
│   3. Sequence Diagram      - Interaction design                 │
│   4. Activity Diagram      - Workflow, business process         │
│   5. State Machine Diagram - Object lifecycle                   │
│   6. Component Diagram     - High-level architecture            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 4.4 UML Notation Basics

### 4.4.1 Class Notation

```
┌─────────────────────────────────────┐
│           <<stereotype>>            │  ← Stereotype (optional)
│          ClassName                  │  ← Class name
├─────────────────────────────────────┤
│  - privateAttribute: Type           │  ← Attributes
│  # protectedAttribute: Type         │    (- private)
│  + publicAttribute: Type            │    (# protected)
│  ~ packageAttribute: Type           │    (+ public)
│  + readonlyAttr: Type {readOnly}    │    (~ package)
├─────────────────────────────────────┤
│  + publicMethod(): ReturnType       │  ← Operations/Methods
│  - privateMethod(param: Type): void │
│  # protectedMethod(): Type          │
│  + staticMethod(): Type             │  ← Underline = static
└─────────────────────────────────────┘
```

### Ví dụ cụ thể:

```
┌─────────────────────────────────────┐
│             <<entity>>              │
│              Customer               │
├─────────────────────────────────────┤
│  - id: int                          │
│  - name: string                     │
│  - email: string                    │
│  - registeredDate: DateTime         │
├─────────────────────────────────────┤
│  + GetOrders(): List<Order>         │
│  + UpdateEmail(email: string): void │
│  + IsActive(): bool                 │
└─────────────────────────────────────┘
```

### 4.4.2 Visibility Modifiers

| Symbol | Visibility | C# Equivalent |
|--------|------------|---------------|
| `+` | Public | `public` |
| `-` | Private | `private` |
| `#` | Protected | `protected` |
| `~` | Package | `internal` |

### 4.4.3 Relationships

```
ASSOCIATION (Liên kết)
─────────────────────────────────────
ClassA ─────────────────────► ClassB    (unidirectional)
ClassA ◄────────────────────► ClassB    (bidirectional)


AGGREGATION (Tập hợp - "has-a" weak)
─────────────────────────────────────
Whole ◇──────────────────────► Part
Team  ◇──────────────────────► Player
(Players can exist without Team)


COMPOSITION (Hợp thành - "has-a" strong)
─────────────────────────────────────
Whole ◆──────────────────────► Part
House ◆──────────────────────► Room
(Rooms cannot exist without House)


INHERITANCE/GENERALIZATION (Kế thừa - "is-a")
─────────────────────────────────────
Subclass ────────────────────▷ Superclass
Dog      ────────────────────▷ Animal


REALIZATION/IMPLEMENTATION (Thực thi interface)
─────────────────────────────────────
Class ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─▷ Interface
Dog   ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─▷ IAnimal


DEPENDENCY (Phụ thuộc - "uses")
─────────────────────────────────────
Client ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─► Supplier
OrderService ─ ─ ─ ─ ─ ─ ─ ─ ─► EmailService
```

### 4.4.4 Multiplicity (Số lượng)

```
1        Exactly one
0..1     Zero or one
*        Zero or more (0..*)
1..*     One or more
n        Exactly n
n..m     Between n and m

Example:
┌──────────┐         ┌──────────┐
│ Customer │ 1    *  │  Order   │
│          │─────────│          │
└──────────┘         └──────────┘
"One customer has zero or more orders"
"Each order belongs to exactly one customer"
```

## 4.5 Ví dụ Class Diagram đầy đủ

### E-Commerce Domain Model:

```
                          ┌─────────────────┐
                          │    <<enum>>     │
                          │   OrderStatus   │
                          ├─────────────────┤
                          │ PENDING         │
                          │ CONFIRMED       │
                          │ SHIPPED         │
                          │ DELIVERED       │
                          │ CANCELLED       │
                          └─────────────────┘
                                   △
                                   │
                                   │
┌─────────────────┐    1    *    ┌─────────────────────────┐
│    Customer     │──────────────│         Order           │
├─────────────────┤              ├─────────────────────────┤
│ - id: int       │              │ - id: int               │
│ - name: string  │              │ - orderDate: DateTime   │
│ - email: string │              │ - status: OrderStatus   │
├─────────────────┤              ├─────────────────────────┤
│ + GetOrders()   │              │ + CalculateTotal(): dec │
│ + PlaceOrder()  │              │ + Cancel(): void        │
└─────────────────┘              └────────────┬────────────┘
                                              │
                                              │ 1
                                              │
                                              ◆
                                              │ *
                                 ┌────────────┴────────────┐
                                 │       OrderItem         │
                                 ├─────────────────────────┤
                                 │ - quantity: int         │
                                 │ - unitPrice: decimal    │
                                 ├─────────────────────────┤
                                 │ + GetSubtotal(): decimal│
                                 └────────────┬────────────┘
                                              │
                                              │ *
                                              │
                                              │ 1
                                 ┌────────────┴────────────┐
                                 │        Product          │
                                 ├─────────────────────────┤
                                 │ - id: int               │
                                 │ - name: string          │
                                 │ - price: decimal        │
                                 │ - stock: int            │
                                 ├─────────────────────────┤
                                 │ + IsInStock(): bool     │
                                 │ + UpdateStock(qty): void│
                                 └─────────────────────────┘
```

## 4.6 UML Tools

### Các công cụ phổ biến:

| Tool | Type | Price | Best For |
|------|------|-------|----------|
| **PlantUML** | Text-based | Free | Developers, version control |
| **Draw.io** | Visual | Free | Quick diagrams |
| **Lucidchart** | Visual | Paid | Collaboration |
| **Enterprise Architect** | Full IDE | Paid | Enterprise projects |
| **Visual Paradigm** | Full IDE | Paid/Free | Professional use |
| **StarUML** | Visual | Paid | Desktop app |
| **Mermaid** | Text-based | Free | Documentation, Markdown |

### PlantUML Example:

```plantuml
@startuml
class Customer {
    - id: int
    - name: string
    - email: string
    + GetOrders(): List<Order>
}

class Order {
    - id: int
    - orderDate: DateTime
    - status: OrderStatus
    + CalculateTotal(): decimal
}

Customer "1" -- "*" Order : places >
@enduml
```

### Mermaid Example (works in GitHub/GitLab):

```mermaid
classDiagram
    class Customer {
        -int id
        -string name
        -string email
        +GetOrders() List~Order~
    }
    
    class Order {
        -int id
        -DateTime orderDate
        +CalculateTotal() decimal
    }
    
    Customer "1" --> "*" Order : places
```

## 4.7 Best Practices khi vẽ UML

### Do's ✅

1. **Keep it simple** - Chỉ vẽ những gì cần thiết
2. **Use consistent notation** - Tuân thủ chuẩn UML
3. **Add notes/comments** - Giải thích khi cần
4. **Layer diagrams** - Từ high-level đến chi tiết
5. **Version control** - Sử dụng text-based tools (PlantUML, Mermaid)

### Don'ts ❌

1. **Don't over-detail** - Không cần vẽ tất cả methods
2. **Don't make huge diagrams** - Chia thành nhiều diagrams nhỏ
3. **Don't forget to update** - Diagrams cũ là diagrams sai
4. **Don't use as code generator** - UML là công cụ giao tiếp

### Mức độ chi tiết theo giai đoạn:

```
┌─────────────────────────────────────────────────────────────────┐
│                    DETAIL LEVELS                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Analysis Phase:                                               │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│   │  Customer   │────│    Order    │────│   Product   │         │
│   └─────────────┘    └─────────────┘    └─────────────┘         │
│   (Only class names and relationships)                          │
│                                                                 │
│   Design Phase:                                                 │
│   ┌─────────────┐                                               │
│   │  Customer   │    + Attributes                               │
│   ├─────────────┤    + Key methods                              │
│   │ - id        │    + Visibility                               │
│   │ - name      │                                               │
│   ├─────────────┤                                               │
│   │ + GetOrders │                                               │
│   └─────────────┘                                               │
│                                                                 │
│   Implementation Phase:                                         │
│   Full details in CODE, not UML                                 │
│   (UML không thay thế code documentation)                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 4.8 Câu hỏi ôn tập

1. UML có bao nhiêu loại diagram? Chia thành mấy nhóm?
2. Phân biệt Aggregation và Composition?
3. Khi nào dùng Class Diagram, khi nào dùng Sequence Diagram?
4. Các visibility modifiers trong UML?
5. Multiplicity là gì? Cho ví dụ?

---
**Tiếp theo**: [Chương 5: Structural Diagrams](./02-structural-diagrams.md)
