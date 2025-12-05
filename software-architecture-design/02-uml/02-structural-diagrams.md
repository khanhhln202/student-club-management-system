# Chương 5: Structural Diagrams (Sơ đồ Cấu trúc)

## 5.1 Class Diagram

Class Diagram là diagram quan trọng nhất trong UML, mô tả cấu trúc tĩnh của hệ thống.

### 5.1.1 Các thành phần của Class

```
┌─────────────────────────────────────────────────┐
│                <<abstract>>                      │ ← Stereotype
│                   Shape                          │ ← Class name (italic = abstract)
├─────────────────────────────────────────────────┤
│  # color: Color                                 │ ← Protected attribute
│  - _id: Guid                                    │ ← Private attribute
│  + Name: string {readOnly}                      │ ← Public readonly
│  + CreatedAt: DateTime = DateTime.Now           │ ← Default value
├─────────────────────────────────────────────────┤
│  + Draw(): void {abstract}                      │ ← Abstract method
│  + Resize(factor: double): void                 │ ← Method with parameter
│  + Clone(): Shape                               │ ← Return type
│  + GetArea(): double                            │
│  + static Create(type: string): Shape           │ ← Static method (underlined)
└─────────────────────────────────────────────────┘
```

### 5.1.2 Relationships chi tiết

#### Association (Liên kết)

```
Unidirectional Association:
┌──────────────┐                     ┌──────────────┐
│   Student    │ ─────────────────── │   Course     │
│              │      enrolls        │              │
└──────────────┘                     └──────────────┘
  
Code:
public class Student
{
    public List<Course> Courses { get; set; }
}
public class Course { }  // Course không biết Student


Bidirectional Association:
┌──────────────┐                     ┌──────────────┐
│   Student    │ ◄───────────────►   │   Course     │
│              │                     │              │
│ + courses    │                     │ + students   │
└──────────────┘                     └──────────────┘

Code:
public class Student
{
    public List<Course> Courses { get; set; }
}
public class Course
{
    public List<Student> Students { get; set; }
}
```

#### Aggregation vs Composition

```
AGGREGATION (Weak "has-a"):
┌──────────────┐        ◇──────────  ┌──────────────┐
│  Department  │ ◇──────────────────│   Employee   │
│              │   1           *     │              │
└──────────────┘                     └──────────────┘
- Employee CÓ THỂ tồn tại mà không có Department
- Khi Department bị xóa, Employee vẫn tồn tại

public class Department
{
    public List<Employee> Employees { get; set; }
}


COMPOSITION (Strong "has-a"):
┌──────────────┐        ◆──────────  ┌──────────────┐
│    Order     │ ◆──────────────────│  OrderItem   │
│              │   1           *     │              │
└──────────────┘                     └──────────────┘
- OrderItem KHÔNG THỂ tồn tại mà không có Order
- Khi Order bị xóa, OrderItem cũng bị xóa

public class Order
{
    private readonly List<OrderItem> _items = new();
    public IReadOnlyList<OrderItem> Items => _items.AsReadOnly();
    
    public void AddItem(Product product, int quantity)
    {
        _items.Add(new OrderItem(this, product, quantity));
    }
}
```

#### Inheritance và Interface Implementation

```
INHERITANCE (Generalization):
┌──────────────┐
│   Animal     │
│              │
│ + Eat()      │
│ + Sleep()    │
└──────┬───────┘
       △
       │
   ┌───┴───┐
   │       │
┌──┴───┐ ┌─┴────┐
│ Dog  │ │ Cat  │
└──────┘ └──────┘


INTERFACE IMPLEMENTATION (Realization):
┌ ─ ─ ─ ─ ─ ─ ─┐
   <<interface>>
│  IFlyable    │
├ ─ ─ ─ ─ ─ ─ ─┤
│ + Fly(): void│
└ ─ ─ ─ ┬ ─ ─ ─┘
        △
        ┊ (dashed line)
        ┊
┌───────┴───────┐
│     Bird      │
├───────────────┤
│ + Fly(): void │
└───────────────┘
```

### 5.1.3 Ví dụ Class Diagram hoàn chỉnh: Library Management System

```
                    ┌─ ─ ─ ─ ─ ─ ─ ─ ─┐
                       <<interface>>
                    │   IBorrowable   │
                    ├─ ─ ─ ─ ─ ─ ─ ─ ─┤
                    │ + Borrow(m)     │
                    │ + Return()      │
                    └ ─ ─ ─ ─ △ ─ ─ ─ ┘
                              ┊
                              ┊
┌─────────────────────────────┴─────────────────────────────┐
│                      <<abstract>>                          │
│                       LibraryItem                          │
├────────────────────────────────────────────────────────────┤
│ # id: string                                               │
│ # title: string                                            │
│ # isAvailable: bool                                        │
├────────────────────────────────────────────────────────────┤
│ + Borrow(member: Member): Result                           │
│ + Return(): void                                           │
│ + abstract GetDetails(): string                            │
└────────────────────────────────────────────────────────────┘
                              △
                              │
           ┌──────────────────┼──────────────────┐
           │                  │                  │
    ┌──────┴──────┐    ┌──────┴──────┐    ┌──────┴──────┐
    │    Book     │    │     DVD     │    │  Magazine   │
    ├─────────────┤    ├─────────────┤    ├─────────────┤
    │ - isbn: str │    │ - duration  │    │ - issueNo   │
    │ - author    │    │ - director  │    │ - publisher │
    │ - pages: int│    │ - rating    │    ├─────────────┤
    ├─────────────┤    ├─────────────┤    │ + GetDet()  │
    │ + GetDet()  │    │ + GetDet()  │    └─────────────┘
    └─────────────┘    └─────────────┘

┌─────────────────┐    borrows    ┌─────────────────┐
│     Member      │ ───────────── │   BorrowRecord  │
├─────────────────┤  1         *  ├─────────────────┤
│ - memberId      │               │ - borrowDate    │
│ - name          │               │ - dueDate       │
│ - email         │               │ - returnDate    │
├─────────────────┤               ├─────────────────┤
│ + BorrowItem()  │               │ + IsOverdue()   │
│ + ReturnItem()  │               │ + CalcFine()    │
│ + GetHistory()  │               └────────┬────────┘
└─────────────────┘                        │
                                           │ 1
                                           │
                                           │ 1
                               ┌───────────┴───────────┐
                               │     LibraryItem       │
                               │    (from above)       │
                               └───────────────────────┘
```

### 5.1.4 C# Implementation

```csharp
// Interface
public interface IBorrowable
{
    Result Borrow(Member member);
    void Return();
}

// Abstract base class
public abstract class LibraryItem : IBorrowable
{
    protected string Id { get; }
    protected string Title { get; }
    protected bool IsAvailable { get; private set; } = true;
    
    protected LibraryItem(string id, string title)
    {
        Id = id;
        Title = title;
    }
    
    public Result Borrow(Member member)
    {
        if (!IsAvailable)
            return Result.Fail("Item is not available");
            
        IsAvailable = false;
        return Result.Ok();
    }
    
    public void Return()
    {
        IsAvailable = true;
    }
    
    public abstract string GetDetails();
}

// Concrete classes
public class Book : LibraryItem
{
    public string ISBN { get; }
    public string Author { get; }
    public int Pages { get; }
    
    public Book(string id, string title, string isbn, string author, int pages) 
        : base(id, title)
    {
        ISBN = isbn;
        Author = author;
        Pages = pages;
    }
    
    public override string GetDetails() 
        => $"Book: {Title} by {Author}, ISBN: {ISBN}, {Pages} pages";
}

public class DVD : LibraryItem
{
    public TimeSpan Duration { get; }
    public string Director { get; }
    public string Rating { get; }
    
    public DVD(string id, string title, TimeSpan duration, string director, string rating)
        : base(id, title)
    {
        Duration = duration;
        Director = director;
        Rating = rating;
    }
    
    public override string GetDetails() 
        => $"DVD: {Title} by {Director}, Duration: {Duration}, Rating: {Rating}";
}
```

---

## 5.2 Component Diagram

Component Diagram mô tả các components và dependencies ở mức high-level.

### 5.2.1 Notation

```
Component:
┌─────────────────────────┐
│    <<component>>        │
│                    ┌──┐ │
│    OrderService    │  │ │
│                    └──┘ │
└─────────────────────────┘

Provided Interface (Lollipop):
         ○─── IOrderService
         │
┌────────┴────────┐
│  OrderService   │
└─────────────────┘

Required Interface (Socket):
         ╭──── IPaymentService
         │
┌────────┴────────┐
│  OrderService   │
└─────────────────┘
```

### 5.2.2 Ví dụ: E-Commerce System

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           E-Commerce System                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌───────────────────┐          ┌───────────────────┐                   │
│  │   <<component>>   │          │   <<component>>   │                   │
│  │                   │          │                   │                   │
│  │   Web Frontend    │─────────▶│   API Gateway     │                   │
│  │                   │  HTTP    │                   │                   │
│  └───────────────────┘          └─────────┬─────────┘                   │
│                                           │                             │
│                    ┌──────────────────────┼──────────────────────┐      │
│                    │                      │                      │      │
│                    ▼                      ▼                      ▼      │
│  ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────┐  │
│  │   <<component>>     │  │   <<component>>     │  │  <<component>>  │  │
│  │                     │  │                     │  │                 │  │
│  │   Order Service     │  │  Product Service    │  │  User Service   │  │
│  │                     │  │                     │  │                 │  │
│  └──────────┬──────────┘  └──────────┬──────────┘  └────────┬────────┘  │
│             │                        │                      │           │
│             │ ○─IOrderRepo           │ ○─IProductRepo       │ ○─IUserRepo│
│             │                        │                      │           │
│             ▼                        ▼                      ▼           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                        <<component>>                             │    │
│  │                                                                  │    │
│  │                      Database Layer                              │    │
│  │                                                                  │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌─────────────────────┐  ┌─────────────────────┐                       │
│  │   <<component>>     │  │   <<component>>     │                       │
│  │                     │  │                     │                       │
│  │  Payment Gateway    │  │  Email Service      │                       │
│  │   (External)        │  │   (External)        │                       │
│  └─────────────────────┘  └─────────────────────┘                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5.3 Package Diagram

Package Diagram tổ chức các classes thành packages (namespaces).

### 5.3.1 Notation

```
┌─────────────────────────────┐
│ ┌──────────┐                │
│ │ Package  │                │
│ └──────────┘                │
│                             │
│  (contents of package)      │
│                             │
└─────────────────────────────┘
```

### 5.3.2 Ví dụ: Clean Architecture Package Structure

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           MyApp.sln                                      │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ ┌──────────────────┐                                            │   │
│   │ │ Presentation     │  (ASP.NET Core Web API)                    │   │
│   │ └──────────────────┘                                            │   │
│   │    - Controllers/                                               │   │
│   │    - Middleware/                                                │   │
│   │    - Filters/                                                   │   │
│   └───────────────────────────────────┬─────────────────────────────┘   │
│                                       │ depends on                      │
│                                       ▼                                 │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ ┌──────────────────┐                                            │   │
│   │ │ Application      │  (Use Cases, DTOs, Interfaces)             │   │
│   │ └──────────────────┘                                            │   │
│   │    - UseCases/                                                  │   │
│   │    - DTOs/                                                      │   │
│   │    - Interfaces/                                                │   │
│   │    - Validators/                                                │   │
│   └───────────────────────────────────┬─────────────────────────────┘   │
│                                       │ depends on                      │
│                                       ▼                                 │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ ┌──────────────────┐                                            │   │
│   │ │ Domain           │  (Entities, Value Objects, Domain Events)  │   │
│   │ └──────────────────┘                                            │   │
│   │    - Entities/                                                  │   │
│   │    - ValueObjects/                                              │   │
│   │    - Events/                                                    │   │
│   │    - Exceptions/                                                │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                       △                                 │
│                                       │ depends on                      │
│   ┌─────────────────────────────────────────────────────────────────┐   │
│   │ ┌──────────────────┐                                            │   │
│   │ │ Infrastructure   │  (Implementations, External Services)      │   │
│   │ └──────────────────┘                                            │   │
│   │    - Persistence/                                               │   │
│   │    - ExternalServices/                                          │   │
│   │    - Identity/                                                  │   │
│   └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

Dependency Rules:
- Presentation → Application → Domain ← Infrastructure
- Domain không phụ thuộc vào bất kỳ layer nào khác
- Infrastructure implements interfaces defined in Application
```

---

## 5.4 Deployment Diagram

Deployment Diagram mô tả cấu hình hardware và software deployment.

### 5.4.1 Notation

```
Node (Physical/Virtual machine):
┌─────────────────────────────┐
│     <<device>>              │
│    WebServer                │
│    ┌───────────────────┐    │
│    │ <<executionEnv>>  │    │
│    │    IIS            │    │
│    │  ┌─────────────┐  │    │
│    │  │ WebApp.dll  │  │    │
│    │  └─────────────┘  │    │
│    └───────────────────┘    │
└─────────────────────────────┘
```

### 5.4.2 Ví dụ: Cloud Deployment

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            <<cloud>>                                     │
│                           Azure Cloud                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    <<device>>                                     │   │
│  │                 Azure App Service                                 │   │
│  │  ┌────────────────────────────────────────────────────────────┐  │   │
│  │  │              <<executionEnvironment>>                       │  │   │
│  │  │                    .NET 8 Runtime                           │  │   │
│  │  │                                                             │  │   │
│  │  │  ┌───────────────┐   ┌───────────────┐   ┌──────────────┐  │  │   │
│  │  │  │  <<artifact>> │   │  <<artifact>> │   │ <<artifact>> │  │  │   │
│  │  │  │   API.dll     │   │  Worker.dll   │   │  Admin.dll   │  │  │   │
│  │  │  └───────────────┘   └───────────────┘   └──────────────┘  │  │   │
│  │  │                                                             │  │   │
│  │  └────────────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│              │                                                          │
│              │ HTTPS                                                    │
│              ▼                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    <<device>>                                     │   │
│  │                   Azure SQL Database                              │   │
│  │  ┌────────────────────────────────────────────────────────────┐  │   │
│  │  │                    <<database>>                             │  │   │
│  │  │                    ProductionDB                             │  │   │
│  │  └────────────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌──────────────────────┐    ┌──────────────────────┐                   │
│  │      <<device>>      │    │      <<device>>      │                   │
│  │   Azure Blob Storage │    │     Azure Redis      │                   │
│  │  ┌────────────────┐  │    │  ┌────────────────┐  │                   │
│  │  │   <<artifact>> │  │    │  │   <<cache>>    │  │                   │
│  │  │  Static Files  │  │    │  │  Session Cache │  │                   │
│  │  └────────────────┘  │    │  └────────────────┘  │                   │
│  └──────────────────────┘    └──────────────────────┘                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                           <<device>>                                     │
│                         Client Browser                                   │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │                     <<executionEnvironment>>                    │     │
│  │                          Browser (Chrome/Firefox)               │     │
│  │  ┌──────────────────────────────────────────────────────────┐  │     │
│  │  │   <<artifact>>                                           │  │     │
│  │  │   React SPA (bundle.js, index.html, styles.css)          │  │     │
│  │  └──────────────────────────────────────────────────────────┘  │     │
│  └────────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5.5 Object Diagram

Object Diagram là snapshot của class diagram tại một thời điểm cụ thể.

### 5.5.1 Notation

```
Class Diagram:                    Object Diagram:
┌─────────────────┐              ┌──────────────────────┐
│    Customer     │              │ customer1: Customer   │
├─────────────────┤              ├──────────────────────┤
│ - name: string  │              │ name = "John Doe"    │
│ - email: string │              │ email = "john@x.com" │
└─────────────────┘              └──────────────────────┘
```

### 5.5.2 Ví dụ: Order Instance

```
┌─────────────────────────┐
│   order1: Order         │
├─────────────────────────┤
│ id = 12345              │
│ orderDate = 2024-01-15  │
│ status = CONFIRMED      │
└───────────┬─────────────┘
            │
            │ contains
            │
    ┌───────┴───────┐
    │               │
┌───┴────────────┐  ┌───┴────────────┐
│ item1: OrderItem│  │ item2: OrderItem│
├────────────────┤  ├────────────────┤
│ quantity = 2   │  │ quantity = 1   │
│ unitPrice = 29 │  │ unitPrice = 49 │
└───────┬────────┘  └───────┬────────┘
        │                   │
        │ for               │ for
        ▼                   ▼
┌───────────────┐   ┌───────────────┐
│ p1: Product   │   │ p2: Product   │
├───────────────┤   ├───────────────┤
│ name = "Book" │   │ name = "Pen"  │
│ price = 29.99 │   │ price = 49.99 │
└───────────────┘   └───────────────┘
```

---

## 5.6 Câu hỏi ôn tập

1. Phân biệt Association, Aggregation và Composition?
2. Khi nào sử dụng Component Diagram thay vì Class Diagram?
3. Package Diagram giúp ích gì trong việc tổ chức code?
4. Deployment Diagram thể hiện những thông tin gì?
5. Object Diagram khác Class Diagram như thế nào?

## 5.7 Bài tập thực hành

### Bài 1: Vẽ Class Diagram
Vẽ Class Diagram cho hệ thống quản lý bệnh viện với:
- Patient, Doctor, Nurse
- Appointment, MedicalRecord
- Department, Ward

### Bài 2: Vẽ Component Diagram
Vẽ Component Diagram cho ứng dụng banking với:
- Mobile App, Web App
- API Gateway
- Account Service, Transaction Service, Notification Service
- External: Payment Network, SMS Provider

### Bài 3: Vẽ Deployment Diagram
Vẽ Deployment Diagram cho ứng dụng microservices trên Kubernetes.

---
**Tiếp theo**: [Chương 6: Behavioral Diagrams](./03-behavioral-diagrams.md)
