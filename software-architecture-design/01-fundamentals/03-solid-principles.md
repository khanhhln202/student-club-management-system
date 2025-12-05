# Chương 3: SOLID Principles

## 3.1 Tổng quan về SOLID

**SOLID** là 5 nguyên tắc thiết kế hướng đối tượng được giới thiệu bởi Robert C. Martin (Uncle Bob), giúp tạo ra code dễ bảo trì, mở rộng và test.

```
┌─────────────────────────────────────────────────────────────────┐
│                      SOLID PRINCIPLES                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   S - Single Responsibility Principle (SRP)                     │
│       "Một class chỉ nên có một lý do để thay đổi"              │
│                                                                 │
│   O - Open/Closed Principle (OCP)                               │
│       "Open for extension, closed for modification"             │
│                                                                 │
│   L - Liskov Substitution Principle (LSP)                       │
│       "Subtype phải thay thế được base type"                    │
│                                                                 │
│   I - Interface Segregation Principle (ISP)                     │
│       "Nhiều interface nhỏ tốt hơn một interface lớn"           │
│                                                                 │
│   D - Dependency Inversion Principle (DIP)                      │
│       "Depend on abstractions, not concretions"                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3.2 Single Responsibility Principle (SRP)

> "A class should have one, and only one, reason to change."

### Khái niệm
Mỗi class/module nên chỉ chịu trách nhiệm cho một chức năng duy nhất. Nếu một class có nhiều lý do để thay đổi, nó đang vi phạm SRP.

### ❌ Vi phạm SRP:

```csharp
public class Employee
{
    public string Name { get; set; }
    public decimal Salary { get; set; }
    
    // Responsibility 1: Domain logic
    public decimal CalculateBonus()
    {
        return Salary * 0.1m;
    }
    
    // Responsibility 2: Persistence
    public void SaveToDatabase()
    {
        using var connection = new SqlConnection("...");
        connection.Open();
        // Save employee to database
    }
    
    // Responsibility 3: Reporting
    public string GenerateReport()
    {
        return $"Employee Report\nName: {Name}\nSalary: {Salary}";
    }
    
    // Responsibility 4: Notification
    public void SendEmail(string message)
    {
        var client = new SmtpClient();
        client.Send("hr@company.com", message);
    }
}
```

**Vấn đề**: Class này sẽ thay đổi khi:
- Business rules thay đổi (bonus calculation)
- Database schema thay đổi
- Report format thay đổi
- Email provider thay đổi

### ✅ Áp dụng SRP:

```csharp
// Domain Entity - chỉ chứa domain logic
public class Employee
{
    public int Id { get; private set; }
    public string Name { get; private set; }
    public decimal Salary { get; private set; }
    
    public Employee(string name, decimal salary)
    {
        Name = name;
        Salary = salary;
    }
    
    public decimal CalculateBonus() => Salary * 0.1m;
}

// Repository - chỉ chịu trách nhiệm persistence
public interface IEmployeeRepository
{
    Task<Employee> GetByIdAsync(int id);
    Task SaveAsync(Employee employee);
}

public class EmployeeRepository : IEmployeeRepository
{
    private readonly AppDbContext _context;
    
    public EmployeeRepository(AppDbContext context)
    {
        _context = context;
    }
    
    public async Task<Employee> GetByIdAsync(int id)
    {
        return await _context.Employees.FindAsync(id);
    }
    
    public async Task SaveAsync(Employee employee)
    {
        _context.Employees.Add(employee);
        await _context.SaveChangesAsync();
    }
}

// Report Generator - chỉ chịu trách nhiệm tạo report
public interface IEmployeeReportGenerator
{
    string Generate(Employee employee);
}

public class EmployeeReportGenerator : IEmployeeReportGenerator
{
    public string Generate(Employee employee)
    {
        return $"Employee Report\nName: {employee.Name}\nSalary: {employee.Salary:C}";
    }
}

// Notification Service - chỉ chịu trách nhiệm gửi thông báo
public interface INotificationService
{
    Task SendAsync(string recipient, string message);
}

public class EmailNotificationService : INotificationService
{
    private readonly IEmailClient _emailClient;
    
    public EmailNotificationService(IEmailClient emailClient)
    {
        _emailClient = emailClient;
    }
    
    public async Task SendAsync(string recipient, string message)
    {
        await _emailClient.SendAsync(recipient, message);
    }
}
```

---

## 3.3 Open/Closed Principle (OCP)

> "Software entities should be open for extension but closed for modification."

### Khái niệm
Code nên có thể mở rộng thêm chức năng mới mà không cần sửa đổi code hiện tại.

### ❌ Vi phạm OCP:

```csharp
public class DiscountCalculator
{
    public decimal CalculateDiscount(Order order)
    {
        // Mỗi khi thêm loại khách hàng mới, phải sửa method này
        switch (order.CustomerType)
        {
            case CustomerType.Regular:
                return order.Total * 0.05m;
            case CustomerType.Premium:
                return order.Total * 0.10m;
            case CustomerType.VIP:
                return order.Total * 0.15m;
            // Thêm Gold customer -> phải sửa code
            case CustomerType.Gold:
                return order.Total * 0.20m;
            default:
                return 0;
        }
    }
}
```

### ✅ Áp dụng OCP:

```csharp
// Abstraction
public interface IDiscountStrategy
{
    decimal Calculate(Order order);
}

// Concrete implementations - có thể thêm mà không sửa code cũ
public class RegularCustomerDiscount : IDiscountStrategy
{
    public decimal Calculate(Order order) => order.Total * 0.05m;
}

public class PremiumCustomerDiscount : IDiscountStrategy
{
    public decimal Calculate(Order order) => order.Total * 0.10m;
}

public class VIPCustomerDiscount : IDiscountStrategy
{
    public decimal Calculate(Order order) => order.Total * 0.15m;
}

// Thêm mới mà không sửa bất kỳ code nào ở trên
public class GoldCustomerDiscount : IDiscountStrategy
{
    public decimal Calculate(Order order) => order.Total * 0.20m;
}

// Calculator sử dụng strategy - closed for modification
public class DiscountCalculator
{
    private readonly IDiscountStrategy _strategy;
    
    public DiscountCalculator(IDiscountStrategy strategy)
    {
        _strategy = strategy;
    }
    
    public decimal CalculateDiscount(Order order)
    {
        return _strategy.Calculate(order);
    }
}

// Factory để tạo strategy phù hợp
public class DiscountStrategyFactory
{
    private readonly Dictionary<CustomerType, IDiscountStrategy> _strategies;
    
    public DiscountStrategyFactory()
    {
        _strategies = new Dictionary<CustomerType, IDiscountStrategy>
        {
            { CustomerType.Regular, new RegularCustomerDiscount() },
            { CustomerType.Premium, new PremiumCustomerDiscount() },
            { CustomerType.VIP, new VIPCustomerDiscount() },
            { CustomerType.Gold, new GoldCustomerDiscount() }
        };
    }
    
    public IDiscountStrategy GetStrategy(CustomerType type)
    {
        return _strategies.TryGetValue(type, out var strategy) 
            ? strategy 
            : new NoDiscount();
    }
}
```

---

## 3.4 Liskov Substitution Principle (LSP)

> "Objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the program."

### Khái niệm
Subclass phải có thể thay thế hoàn toàn base class mà không làm hỏng chương trình.

### ❌ Vi phạm LSP (Classic example: Square/Rectangle):

```csharp
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    
    public int CalculateArea() => Width * Height;
}

public class Square : Rectangle
{
    private int _side;
    
    public override int Width
    {
        get => _side;
        set => _side = value;  // Setting width also sets height
    }
    
    public override int Height
    {
        get => _side;
        set => _side = value;  // Setting height also sets width
    }
}

// Test code - expects Rectangle behavior
public void TestRectangle(Rectangle rect)
{
    rect.Width = 5;
    rect.Height = 10;
    
    // Expect area = 50
    var area = rect.CalculateArea();
    
    // If rect is actually a Square, area = 100 (10 * 10)
    // LSP violated!
    Debug.Assert(area == 50); // Fails for Square!
}
```

### ✅ Áp dụng LSP:

```csharp
// Approach 1: Use interfaces
public interface IShape
{
    int CalculateArea();
}

public class Rectangle : IShape
{
    public int Width { get; }
    public int Height { get; }
    
    public Rectangle(int width, int height)
    {
        Width = width;
        Height = height;
    }
    
    public int CalculateArea() => Width * Height;
}

public class Square : IShape
{
    public int Side { get; }
    
    public Square(int side)
    {
        Side = side;
    }
    
    public int CalculateArea() => Side * Side;
}

// Approach 2: Immutable base class
public abstract class Shape
{
    public abstract int CalculateArea();
}

public class ImmutableRectangle : Shape
{
    public int Width { get; }
    public int Height { get; }
    
    public ImmutableRectangle(int width, int height)
    {
        Width = width;
        Height = height;
    }
    
    public override int CalculateArea() => Width * Height;
    
    public ImmutableRectangle WithWidth(int width) 
        => new ImmutableRectangle(width, Height);
        
    public ImmutableRectangle WithHeight(int height) 
        => new ImmutableRectangle(Width, height);
}
```

### LSP Guidelines:

```
┌─────────────────────────────────────────────────────────────────┐
│                    LSP RULES                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Preconditions cannot be strengthened in subtype             │
│     (Điều kiện đầu vào không được chặt hơn)                     │
│                                                                 │
│  2. Postconditions cannot be weakened in subtype                │
│     (Điều kiện đầu ra không được lỏng hơn)                      │
│                                                                 │
│  3. Invariants must be preserved in subtype                     │
│     (Bất biến phải được giữ nguyên)                             │
│                                                                 │
│  4. History constraint: Subtype should not add new methods      │
│     that mutate state in ways the base type cannot              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3.5 Interface Segregation Principle (ISP)

> "Clients should not be forced to depend upon interfaces they do not use."

### Khái niệm
Không nên ép client implement các method mà họ không cần. Nhiều interface nhỏ, chuyên biệt tốt hơn một interface lớn, đa năng.

### ❌ Vi phạm ISP (Fat Interface):

```csharp
public interface IWorker
{
    void Work();
    void Eat();
    void Sleep();
    void AttendMeeting();
    void TakeVacation();
    void ReceiveSalary();
}

public class HumanWorker : IWorker
{
    public void Work() { /* implementation */ }
    public void Eat() { /* implementation */ }
    public void Sleep() { /* implementation */ }
    public void AttendMeeting() { /* implementation */ }
    public void TakeVacation() { /* implementation */ }
    public void ReceiveSalary() { /* implementation */ }
}

public class RobotWorker : IWorker
{
    public void Work() { /* implementation */ }
    
    // Robots don't eat, sleep, take vacation, or receive salary!
    public void Eat() => throw new NotImplementedException();
    public void Sleep() => throw new NotImplementedException();
    public void AttendMeeting() { /* maybe robots can do this */ }
    public void TakeVacation() => throw new NotImplementedException();
    public void ReceiveSalary() => throw new NotImplementedException();
}
```

### ✅ Áp dụng ISP:

```csharp
// Segregated interfaces
public interface IWorkable
{
    void Work();
}

public interface IFeedable
{
    void Eat();
}

public interface ISleepable
{
    void Sleep();
}

public interface IMeetingAttendee
{
    void AttendMeeting();
}

public interface IEmployee
{
    void TakeVacation();
    void ReceiveSalary();
}

// Human implements all relevant interfaces
public class HumanWorker : IWorkable, IFeedable, ISleepable, 
                           IMeetingAttendee, IEmployee
{
    public void Work() { /* implementation */ }
    public void Eat() { /* implementation */ }
    public void Sleep() { /* implementation */ }
    public void AttendMeeting() { /* implementation */ }
    public void TakeVacation() { /* implementation */ }
    public void ReceiveSalary() { /* implementation */ }
}

// Robot only implements what it needs
public class RobotWorker : IWorkable, IMeetingAttendee
{
    public void Work() { /* implementation */ }
    public void AttendMeeting() { /* implementation */ }
}

// Usage - depend only on what you need
public class WorkScheduler
{
    private readonly IEnumerable<IWorkable> _workers;
    
    public WorkScheduler(IEnumerable<IWorkable> workers)
    {
        _workers = workers;
    }
    
    public void AssignWork()
    {
        foreach (var worker in _workers)
        {
            worker.Work();
        }
    }
}
```

### Real-world example - Repository pattern:

```csharp
// ❌ Fat repository interface
public interface IRepository<T>
{
    Task<T> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
    Task<int> CountAsync();
    Task<bool> ExistsAsync(int id);
    Task<IEnumerable<T>> SearchAsync(string query);
    Task BulkInsertAsync(IEnumerable<T> entities);
    Task<T> GetWithIncludesAsync(int id, params string[] includes);
}

// ✅ Segregated repository interfaces
public interface IReadRepository<T>
{
    Task<T> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<bool> ExistsAsync(int id);
}

public interface IWriteRepository<T>
{
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}

public interface IBulkRepository<T>
{
    Task BulkInsertAsync(IEnumerable<T> entities);
    Task BulkUpdateAsync(IEnumerable<T> entities);
}

public interface ISearchableRepository<T>
{
    Task<IEnumerable<T>> SearchAsync(string query);
}

// Combine as needed
public interface IUserRepository : IReadRepository<User>, 
                                    IWriteRepository<User>,
                                    ISearchableRepository<User>
{
    Task<User> GetByEmailAsync(string email);
}
```

---

## 3.6 Dependency Inversion Principle (DIP)

> "High-level modules should not depend on low-level modules. Both should depend on abstractions."

### Khái niệm
- High-level modules không nên phụ thuộc vào low-level modules
- Cả hai nên phụ thuộc vào abstractions
- Abstractions không nên phụ thuộc vào details
- Details nên phụ thuộc vào abstractions

```
WITHOUT DIP:                          WITH DIP:
                                      
┌─────────────────┐                   ┌─────────────────┐
│   OrderService  │                   │   OrderService  │
│  (High-level)   │                   │  (High-level)   │
└────────┬────────┘                   └────────┬────────┘
         │                                     │
         │ depends on                          │ depends on
         ▼                                     ▼
┌─────────────────┐                   ┌─────────────────┐
│  SqlRepository  │                   │  IRepository    │ ◄── Abstraction
│  (Low-level)    │                   │  (Interface)    │
└─────────────────┘                   └────────┬────────┘
                                               │
                                               │ implements
                                               ▼
                                      ┌─────────────────┐
                                      │  SqlRepository  │
                                      │  (Low-level)    │
                                      └─────────────────┘
```

### ❌ Vi phạm DIP:

```csharp
// High-level module directly depends on low-level module
public class OrderService
{
    // Direct dependency on concrete implementation
    private readonly SqlOrderRepository _repository;
    private readonly SmtpEmailSender _emailSender;
    private readonly StripePaymentProcessor _paymentProcessor;
    
    public OrderService()
    {
        _repository = new SqlOrderRepository();
        _emailSender = new SmtpEmailSender();
        _paymentProcessor = new StripePaymentProcessor();
    }
    
    public void PlaceOrder(Order order)
    {
        _repository.Save(order);
        _paymentProcessor.Process(order.Total);
        _emailSender.Send(order.CustomerEmail, "Order confirmed");
    }
}
```

**Vấn đề**:
- Không thể test OrderService mà không có database thật
- Không thể đổi payment processor mà không sửa OrderService
- Tight coupling với implementation cụ thể

### ✅ Áp dụng DIP:

```csharp
// Abstractions (interfaces)
public interface IOrderRepository
{
    Task SaveAsync(Order order);
    Task<Order> GetByIdAsync(int id);
}

public interface IEmailSender
{
    Task SendAsync(string to, string subject, string body);
}

public interface IPaymentProcessor
{
    Task<PaymentResult> ProcessAsync(decimal amount, PaymentDetails details);
}

// High-level module depends on abstractions
public class OrderService
{
    private readonly IOrderRepository _repository;
    private readonly IEmailSender _emailSender;
    private readonly IPaymentProcessor _paymentProcessor;
    
    // Dependencies injected through constructor
    public OrderService(
        IOrderRepository repository,
        IEmailSender emailSender,
        IPaymentProcessor paymentProcessor)
    {
        _repository = repository;
        _emailSender = emailSender;
        _paymentProcessor = paymentProcessor;
    }
    
    public async Task<Result> PlaceOrderAsync(Order order)
    {
        var paymentResult = await _paymentProcessor.ProcessAsync(
            order.Total, 
            order.PaymentDetails);
            
        if (!paymentResult.IsSuccess)
            return Result.Fail(paymentResult.Error);
            
        await _repository.SaveAsync(order);
        await _emailSender.SendAsync(
            order.CustomerEmail, 
            "Order Confirmed", 
            $"Your order #{order.Id} has been placed.");
            
        return Result.Ok();
    }
}

// Low-level modules implement abstractions
public class SqlOrderRepository : IOrderRepository
{
    private readonly AppDbContext _context;
    
    public SqlOrderRepository(AppDbContext context)
    {
        _context = context;
    }
    
    public async Task SaveAsync(Order order)
    {
        _context.Orders.Add(order);
        await _context.SaveChangesAsync();
    }
    
    public async Task<Order> GetByIdAsync(int id)
    {
        return await _context.Orders.FindAsync(id);
    }
}

public class SendGridEmailSender : IEmailSender
{
    private readonly SendGridClient _client;
    
    public async Task SendAsync(string to, string subject, string body)
    {
        var message = new SendGridMessage
        {
            From = new EmailAddress("noreply@shop.com"),
            Subject = subject,
            PlainTextContent = body
        };
        message.AddTo(to);
        await _client.SendEmailAsync(message);
    }
}

// Dependency Injection setup (ASP.NET Core)
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddScoped<IOrderRepository, SqlOrderRepository>();
        services.AddScoped<IEmailSender, SendGridEmailSender>();
        services.AddScoped<IPaymentProcessor, StripePaymentProcessor>();
        services.AddScoped<OrderService>();
    }
}
```

### Testing với DIP:

```csharp
public class OrderServiceTests
{
    [Fact]
    public async Task PlaceOrder_ShouldSaveOrder_WhenPaymentSucceeds()
    {
        // Arrange - sử dụng mock objects
        var mockRepo = new Mock<IOrderRepository>();
        var mockEmail = new Mock<IEmailSender>();
        var mockPayment = new Mock<IPaymentProcessor>();
        
        mockPayment
            .Setup(p => p.ProcessAsync(It.IsAny<decimal>(), It.IsAny<PaymentDetails>()))
            .ReturnsAsync(PaymentResult.Success());
        
        var service = new OrderService(
            mockRepo.Object, 
            mockEmail.Object, 
            mockPayment.Object);
        
        var order = new Order { Total = 100m, CustomerEmail = "test@test.com" };
        
        // Act
        var result = await service.PlaceOrderAsync(order);
        
        // Assert
        result.IsSuccess.Should().BeTrue();
        mockRepo.Verify(r => r.SaveAsync(order), Times.Once);
        mockEmail.Verify(e => e.SendAsync(
            order.CustomerEmail, 
            It.IsAny<string>(), 
            It.IsAny<string>()), Times.Once);
    }
}
```

---

## 3.7 Tóm tắt SOLID

```
┌─────────────────────────────────────────────────────────────────────┐
│                         SOLID SUMMARY                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────┐                                                            │
│  │  S  │  Single Responsibility                                     │
│  └─────┘  → Một class = Một trách nhiệm                             │
│           → Dễ hiểu, dễ test, dễ maintain                           │
│                                                                     │
│  ┌─────┐                                                            │
│  │  O  │  Open/Closed                                               │
│  └─────┘  → Mở rộng bằng cách thêm code mới                         │
│           → Không sửa code cũ đang hoạt động                        │
│                                                                     │
│  ┌─────┐                                                            │
│  │  L  │  Liskov Substitution                                       │
│  └─────┘  → Subclass thay thế được base class                       │
│           → Không phá vỡ contract của base class                    │
│                                                                     │
│  ┌─────┐                                                            │
│  │  I  │  Interface Segregation                                     │
│  └─────┘  → Nhiều interface nhỏ > một interface lớn                 │
│           → Client chỉ phụ thuộc vào những gì cần                   │
│                                                                     │
│  ┌─────┐                                                            │
│  │  D  │  Dependency Inversion                                      │
│  └─────┘  → Phụ thuộc vào abstraction                               │
│           → Dễ test, dễ thay đổi implementation                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 3.8 Câu hỏi ôn tập

1. Cho một ví dụ class vi phạm SRP và cách refactor?
2. Làm thế nào OCP giúp giảm bug khi thêm feature mới?
3. Tại sao Square không nên kế thừa Rectangle?
4. Khi nào nên tách interface theo ISP?
5. DIP và Dependency Injection khác nhau như thế nào?
6. Viết unit test cho một service áp dụng DIP?

## 3.9 Bài tập thực hành

### Bài 1: Refactor vi phạm SRP
```csharp
// Refactor class này theo SRP
public class Invoice
{
    public List<InvoiceItem> Items { get; set; }
    
    public decimal CalculateTotal() { /* ... */ }
    public void SaveToDatabase() { /* ... */ }
    public void SendByEmail(string email) { /* ... */ }
    public void PrintToPDF() { /* ... */ }
}
```

### Bài 2: Áp dụng OCP
```csharp
// Refactor để có thể thêm shipping method mới mà không sửa code
public class ShippingCalculator
{
    public decimal Calculate(Order order, string shippingMethod)
    {
        switch (shippingMethod)
        {
            case "standard": return order.Weight * 1.0m;
            case "express": return order.Weight * 2.5m;
            case "overnight": return order.Weight * 5.0m;
            default: throw new ArgumentException("Unknown method");
        }
    }
}
```

### Bài 3: Áp dụng DIP
```csharp
// Refactor để có thể unit test NotificationService
public class NotificationService
{
    public void Notify(string userId, string message)
    {
        var user = new UserRepository().GetById(userId);
        new SmtpEmailSender().Send(user.Email, message);
        new DatabaseLogger().Log($"Notified {userId}");
    }
}
```

---
**Tiếp theo**: [Chương 4: UML Overview](../02-uml/01-uml-overview.md)
