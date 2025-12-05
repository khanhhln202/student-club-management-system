# Chương 2: Nguyên tắc Thiết kế Phần mềm

## 2.1 Tổng quan về Design Principles

**Design Principles** là các nguyên tắc hướng dẫn để tạo ra phần mềm chất lượng cao, dễ bảo trì và mở rộng.

```
┌─────────────────────────────────────────────────────────────┐
│                   DESIGN PRINCIPLES                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   Low-Level Principles          High-Level Principles       │
│   ┌─────────────────┐          ┌─────────────────┐          │
│   │  DRY            │          │  Separation of  │          │
│   │  KISS           │          │  Concerns       │          │
│   │  YAGNI          │          │                 │          │
│   └─────────────────┘          │  Modularity     │          │
│                                │                 │          │
│   ┌─────────────────┐          │  Information    │          │
│   │  SOLID          │          │  Hiding         │          │
│   │  Principles     │          └─────────────────┘          │
│   └─────────────────┘                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 2.2 DRY - Don't Repeat Yourself

> "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system."

### ❌ Vi phạm DRY:

```csharp
public class OrderService
{
    public decimal CalculateTotalWithTax(Order order)
    {
        decimal total = 0;
        foreach (var item in order.Items)
        {
            total += item.Price * item.Quantity;
        }
        return total * 1.1m; // 10% tax
    }
}

public class ReportService
{
    public decimal GetOrderTotal(Order order)
    {
        decimal total = 0;
        foreach (var item in order.Items)
        {
            total += item.Price * item.Quantity;
        }
        return total * 1.1m; // Duplicate logic!
    }
}
```

### ✅ Áp dụng DRY:

```csharp
public class Order
{
    public List<OrderItem> Items { get; set; }
    
    public decimal CalculateSubtotal()
    {
        return Items.Sum(item => item.Price * item.Quantity);
    }
    
    public decimal CalculateTotalWithTax(decimal taxRate = 0.1m)
    {
        return CalculateSubtotal() * (1 + taxRate);
    }
}

public class OrderService
{
    public decimal GetTotal(Order order) => order.CalculateTotalWithTax();
}

public class ReportService
{
    public decimal GetOrderTotal(Order order) => order.CalculateTotalWithTax();
}
```

## 2.3 KISS - Keep It Simple, Stupid

> "Simplicity is the ultimate sophistication." - Leonardo da Vinci

### ❌ Over-engineering:

```csharp
public interface IEmailValidatorStrategy
{
    bool Validate(string email);
}

public class RegexEmailValidator : IEmailValidatorStrategy
{
    public bool Validate(string email)
    {
        var pattern = @"^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$";
        return Regex.IsMatch(email, pattern);
    }
}

public class EmailValidatorFactory
{
    public IEmailValidatorStrategy CreateValidator(string type)
    {
        return type switch
        {
            "regex" => new RegexEmailValidator(),
            _ => throw new ArgumentException("Unknown validator type")
        };
    }
}

public class EmailValidationContext
{
    private readonly IEmailValidatorStrategy _strategy;
    
    public EmailValidationContext(IEmailValidatorStrategy strategy)
    {
        _strategy = strategy;
    }
    
    public bool Execute(string email) => _strategy.Validate(email);
}
```

### ✅ KISS approach:

```csharp
public static class EmailValidator
{
    public static bool IsValid(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            return false;
            
        try
        {
            var addr = new System.Net.Mail.MailAddress(email);
            return addr.Address == email;
        }
        catch
        {
            return false;
        }
    }
}

// Usage:
if (EmailValidator.IsValid(userEmail))
{
    // proceed
}
```

## 2.4 YAGNI - You Aren't Gonna Need It

> "Always implement things when you actually need them, never when you just foresee that you need them."

### ❌ Premature generalization:

```csharp
public interface IRepository<T> where T : class
{
    Task<T> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<IEnumerable<T>> FindAsync(Expression<Func<T, bool>> predicate);
    Task<T> AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
    Task<int> CountAsync();
    Task<bool> ExistsAsync(int id);
    Task<IEnumerable<T>> GetPagedAsync(int page, int pageSize);
    // ... 20 more methods that might never be used
}
```

### ✅ YAGNI approach:

```csharp
// Start with what you need NOW
public interface IUserRepository
{
    Task<User> GetByIdAsync(int id);
    Task<User> GetByEmailAsync(string email);
    Task<User> AddAsync(User user);
}

// Add more methods WHEN needed, not before
```

## 2.5 Separation of Concerns (SoC)

> "Each module or component should have one, and only one, reason to change."

```
┌─────────────────────────────────────────────────────────────┐
│                    SEPARATION OF CONCERNS                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌─────────────┐                                           │
│   │ Presentation│  UI, Views, Controllers                   │
│   │    Layer    │  Concern: How to display data             │
│   └──────┬──────┘                                           │
│          │                                                  │
│   ┌──────▼──────┐                                           │
│   │  Business   │  Services, Domain Logic                   │
│   │    Layer    │  Concern: Business rules                  │
│   └──────┬──────┘                                           │
│          │                                                  │
│   ┌──────▼──────┐                                           │
│   │    Data     │  Repositories, Data Access                │
│   │    Layer    │  Concern: Data persistence                │
│   └─────────────┘                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Ví dụ SoC trong .NET:

```csharp
// ❌ Mixed concerns
public class UserController : Controller
{
    public IActionResult Register(RegisterViewModel model)
    {
        // Validation (should be in validator)
        if (string.IsNullOrEmpty(model.Email))
            return BadRequest("Email is required");
            
        // Business logic (should be in service)
        if (_context.Users.Any(u => u.Email == model.Email))
            return BadRequest("Email already exists");
            
        // Data access (should be in repository)
        var user = new User { Email = model.Email };
        _context.Users.Add(user);
        _context.SaveChanges();
        
        // Email sending (should be in separate service)
        var client = new SmtpClient();
        client.Send("noreply@app.com", model.Email, "Welcome", "...");
        
        return Ok();
    }
}

// ✅ Proper separation
public class UserController : Controller
{
    private readonly IUserService _userService;
    
    public UserController(IUserService userService)
    {
        _userService = userService;
    }
    
    [HttpPost]
    public async Task<IActionResult> Register([FromBody] RegisterRequest request)
    {
        var result = await _userService.RegisterAsync(request);
        return result.IsSuccess ? Ok(result.Value) : BadRequest(result.Error);
    }
}

public class UserService : IUserService
{
    private readonly IUserRepository _repository;
    private readonly IEmailService _emailService;
    private readonly IValidator<RegisterRequest> _validator;
    
    public async Task<Result<UserDto>> RegisterAsync(RegisterRequest request)
    {
        // Validation
        var validation = await _validator.ValidateAsync(request);
        if (!validation.IsValid)
            return Result.Fail<UserDto>(validation.Errors);
        
        // Business logic
        if (await _repository.ExistsByEmailAsync(request.Email))
            return Result.Fail<UserDto>("Email already exists");
        
        // Create user
        var user = new User(request.Email, request.Password);
        await _repository.AddAsync(user);
        
        // Send welcome email
        await _emailService.SendWelcomeEmailAsync(user.Email);
        
        return Result.Ok(user.ToDto());
    }
}
```

## 2.6 Information Hiding (Encapsulation)

> "The details of a module's implementation should be hidden from other modules."

```csharp
// ❌ Exposing internal details
public class BankAccount
{
    public decimal Balance;  // Public field - can be modified directly
    public List<Transaction> Transactions = new();
}

// Usage (dangerous):
account.Balance = 1000000;  // Set balance directly!
account.Transactions.Clear();  // Clear all transactions!

// ✅ Proper encapsulation
public class BankAccount
{
    private decimal _balance;
    private readonly List<Transaction> _transactions = new();
    
    public decimal Balance => _balance;
    public IReadOnlyList<Transaction> Transactions => _transactions.AsReadOnly();
    
    public Result Deposit(decimal amount)
    {
        if (amount <= 0)
            return Result.Fail("Amount must be positive");
            
        _balance += amount;
        _transactions.Add(new Transaction(TransactionType.Deposit, amount));
        return Result.Ok();
    }
    
    public Result Withdraw(decimal amount)
    {
        if (amount <= 0)
            return Result.Fail("Amount must be positive");
        if (amount > _balance)
            return Result.Fail("Insufficient funds");
            
        _balance -= amount;
        _transactions.Add(new Transaction(TransactionType.Withdrawal, amount));
        return Result.Ok();
    }
}
```

## 2.7 Coupling và Cohesion

### Coupling (Độ liên kết)

```
LOW COUPLING (Tốt)                    HIGH COUPLING (Xấu)
┌─────────┐      ┌─────────┐         ┌─────────┐
│ Module  │      │ Module  │         │ Module  │
│    A    │─────▶│    B    │         │    A    │─┬──▶ Module B
└─────────┘      └─────────┘         └─────────┘ ├──▶ Module C
                                                  ├──▶ Module D
Communicate via                                   ├──▶ Module E
interface/abstraction                             └──▶ Module F

Thay đổi B không                      Thay đổi bất kỳ module
ảnh hưởng A                           có thể ảnh hưởng A
```

### Cohesion (Độ gắn kết)

```
HIGH COHESION (Tốt)                   LOW COHESION (Xấu)
┌──────────────────────┐              ┌──────────────────────┐
│    UserService       │              │    UtilityClass      │
├──────────────────────┤              ├──────────────────────┤
│ - CreateUser()       │              │ - CreateUser()       │
│ - GetUser()          │              │ - SendEmail()        │
│ - UpdateUser()       │              │ - GeneratePDF()      │
│ - DeleteUser()       │              │ - CalculateTax()     │
│ - ValidateUser()     │              │ - ResizeImage()      │
└──────────────────────┘              └──────────────────────┘

Tất cả methods liên                   Methods không liên quan
quan đến User                         đến nhau
```

### Mục tiêu: Low Coupling + High Cohesion

```csharp
// ❌ Low cohesion, high coupling
public class Helper
{
    private readonly DbContext _context;
    private readonly SmtpClient _smtp;
    private readonly HttpClient _http;
    
    public User GetUser(int id) => _context.Users.Find(id);
    public void SendEmail(string to, string body) => _smtp.Send(...);
    public string CallApi(string url) => _http.GetAsync(url).Result;
    public decimal CalculateTax(decimal amount) => amount * 0.1m;
}

// ✅ High cohesion, low coupling
public interface IUserRepository
{
    User GetById(int id);
}

public interface IEmailService
{
    Task SendAsync(string to, string body);
}

public interface IApiClient
{
    Task<T> GetAsync<T>(string endpoint);
}

public interface ITaxCalculator
{
    decimal Calculate(decimal amount);
}
```

## 2.8 Composition over Inheritance

> "Favor object composition over class inheritance."

### ❌ Inheritance abuse:

```csharp
public class Bird
{
    public virtual void Fly() => Console.WriteLine("Flying");
}

public class Duck : Bird
{
    public void Quack() => Console.WriteLine("Quack");
}

public class Penguin : Bird
{
    public override void Fly() 
    {
        throw new NotSupportedException("Penguins can't fly!");
    }
}
```

### ✅ Composition approach:

```csharp
public interface IFlyBehavior
{
    void Fly();
}

public interface ISwimBehavior
{
    void Swim();
}

public class FlyWithWings : IFlyBehavior
{
    public void Fly() => Console.WriteLine("Flying with wings");
}

public class NoFly : IFlyBehavior
{
    public void Fly() => Console.WriteLine("Can't fly");
}

public class Bird
{
    private readonly IFlyBehavior _flyBehavior;
    private readonly ISwimBehavior _swimBehavior;
    
    public Bird(IFlyBehavior flyBehavior, ISwimBehavior swimBehavior)
    {
        _flyBehavior = flyBehavior;
        _swimBehavior = swimBehavior;
    }
    
    public void PerformFly() => _flyBehavior.Fly();
    public void PerformSwim() => _swimBehavior.Swim();
}

// Usage:
var duck = new Bird(new FlyWithWings(), new SwimBehavior());
var penguin = new Bird(new NoFly(), new SwimBehavior());
```

## 2.9 Fail Fast Principle

> "A system should be designed to fail immediately and visibly when an error occurs."

```csharp
// ❌ Silent failure
public User GetUser(int id)
{
    try
    {
        return _repository.GetById(id);
    }
    catch
    {
        return null; // Swallowing exception
    }
}

// ✅ Fail fast
public User GetUser(int id)
{
    if (id <= 0)
        throw new ArgumentException("ID must be positive", nameof(id));
        
    var user = _repository.GetById(id);
    
    if (user == null)
        throw new EntityNotFoundException($"User with ID {id} not found");
        
    return user;
}

// Or using Result pattern:
public Result<User> GetUser(int id)
{
    if (id <= 0)
        return Result.Fail<User>("ID must be positive");
        
    var user = _repository.GetById(id);
    
    return user != null 
        ? Result.Ok(user) 
        : Result.Fail<User>($"User with ID {id} not found");
}
```

## 2.10 Câu hỏi ôn tập

1. Giải thích nguyên tắc DRY với một ví dụ?
2. KISS và YAGNI khác nhau như thế nào?
3. Separation of Concerns giúp ích gì cho việc bảo trì code?
4. Tại sao "Low Coupling, High Cohesion" là mục tiêu quan trọng?
5. Khi nào nên dùng Composition thay vì Inheritance?

---
**Tiếp theo**: [Chương 3: SOLID Principles](./03-solid-principles.md)
