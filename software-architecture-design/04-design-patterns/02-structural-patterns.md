# Chương 9: Structural Design Patterns

## 9.1 Tổng quan

**Structural Patterns** tập trung vào cách compose classes và objects để tạo thành các cấu trúc lớn hơn trong khi vẫn giữ tính linh hoạt và hiệu quả.

```
┌─────────────────────────────────────────────────────────────────┐
│                   STRUCTURAL PATTERNS (GoF)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────┐    Chuyển đổi interface của một class     │
│   │     Adapter     │    sang interface khác mà client mong đợi │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Tách abstraction khỏi implementation   │
│   │     Bridge      │    để cả hai có thể thay đổi độc lập      │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Compose objects thành tree structures  │
│   │    Composite    │    để đại diện part-whole hierarchies     │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Thêm responsibilities cho objects      │
│   │    Decorator    │    động mà không sửa class                │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Cung cấp unified interface cho         │
│   │     Facade      │    một subsystem phức tạp                 │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Chia sẻ objects để tiết kiệm memory    │
│   │    Flyweight    │    khi có số lượng lớn objects tương tự   │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Cung cấp placeholder/surrogate         │
│   │      Proxy      │    cho object khác để kiểm soát access    │
│   └─────────────────┘                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 9.2 Adapter Pattern

### Mục đích
Chuyển đổi interface của một class thành interface khác mà clients mong đợi. Adapter cho phép classes làm việc cùng nhau mà bình thường không thể vì incompatible interfaces.

### UML Diagram

```
Class Adapter (using inheritance):
┌──────────────────┐
│   <<interface>>  │
│      ITarget     │
├──────────────────┤
│ + Request(): void│
└────────┬─────────┘
         △
         │ implements
         │
┌────────┴─────────┐        ┌──────────────────┐
│     Adapter      │───────▶│     Adaptee      │
├──────────────────┤ extends├──────────────────┤
│                  │        │ + SpecificReq()  │
├──────────────────┤        └──────────────────┘
│ + Request()      │
│   // calls       │
│   // SpecificReq │
└──────────────────┘


Object Adapter (using composition):
┌──────────────────┐
│   <<interface>>  │
│      ITarget     │
├──────────────────┤
│ + Request(): void│
└────────┬─────────┘
         △
         │ implements
         │
┌────────┴─────────┐        ┌──────────────────┐
│     Adapter      │───────▶│     Adaptee      │
├──────────────────┤  has   ├──────────────────┤
│ - adaptee        │        │ + SpecificReq()  │
├──────────────────┤        └──────────────────┘
│ + Request()      │
│   // delegates   │
│   // to adaptee  │
└──────────────────┘
```

### Implementation trong C#

```csharp
// Target interface - what client expects
public interface IPaymentProcessor
{
    PaymentResult ProcessPayment(decimal amount, string currency, PaymentDetails details);
}

// Adaptee - existing third-party service with different interface
public class StripePaymentService
{
    public StripeResponse ChargeCard(
        int amountInCents, 
        string currencyCode, 
        string cardNumber,
        int expMonth,
        int expYear,
        string cvv)
    {
        // Stripe-specific implementation
        Console.WriteLine($"Stripe: Charging {amountInCents} cents in {currencyCode}");
        return new StripeResponse { Succeeded = true, TransactionId = Guid.NewGuid().ToString() };
    }
}

public class StripeResponse
{
    public bool Succeeded { get; set; }
    public string TransactionId { get; set; }
    public string ErrorMessage { get; set; }
}

// Adapter - makes StripePaymentService work with IPaymentProcessor
public class StripePaymentAdapter : IPaymentProcessor
{
    private readonly StripePaymentService _stripeService;
    
    public StripePaymentAdapter(StripePaymentService stripeService)
    {
        _stripeService = stripeService;
    }
    
    public PaymentResult ProcessPayment(decimal amount, string currency, PaymentDetails details)
    {
        // Convert from our domain to Stripe's format
        int amountInCents = (int)(amount * 100);
        
        var response = _stripeService.ChargeCard(
            amountInCents,
            currency.ToUpper(),
            details.CardNumber,
            details.ExpiryMonth,
            details.ExpiryYear,
            details.Cvv);
        
        // Convert Stripe response back to our domain
        return new PaymentResult
        {
            IsSuccess = response.Succeeded,
            TransactionId = response.TransactionId,
            ErrorMessage = response.ErrorMessage
        };
    }
}

// Another adaptee - PayPal
public class PayPalService
{
    public PayPalResult ExecutePayment(PayPalRequest request)
    {
        Console.WriteLine($"PayPal: Processing {request.Amount} {request.Currency}");
        return new PayPalResult { Status = "COMPLETED", Id = Guid.NewGuid().ToString() };
    }
}

public class PayPalAdapter : IPaymentProcessor
{
    private readonly PayPalService _paypalService;
    
    public PayPalAdapter(PayPalService paypalService)
    {
        _paypalService = paypalService;
    }
    
    public PaymentResult ProcessPayment(decimal amount, string currency, PaymentDetails details)
    {
        var request = new PayPalRequest
        {
            Amount = amount.ToString("F2"),
            Currency = currency,
            PayerEmail = details.Email
        };
        
        var result = _paypalService.ExecutePayment(request);
        
        return new PaymentResult
        {
            IsSuccess = result.Status == "COMPLETED",
            TransactionId = result.Id
        };
    }
}

// Client code - works with any payment processor
public class CheckoutService
{
    private readonly IPaymentProcessor _paymentProcessor;
    
    public CheckoutService(IPaymentProcessor paymentProcessor)
    {
        _paymentProcessor = paymentProcessor;
    }
    
    public async Task<CheckoutResult> ProcessCheckout(Order order, PaymentDetails payment)
    {
        var result = _paymentProcessor.ProcessPayment(
            order.Total, 
            order.Currency, 
            payment);
            
        return new CheckoutResult { Success = result.IsSuccess };
    }
}

// Usage - can switch payment providers without changing client code
// In DI configuration:
services.AddScoped<StripePaymentService>();
services.AddScoped<IPaymentProcessor, StripePaymentAdapter>();
// Or:
// services.AddScoped<PayPalService>();
// services.AddScoped<IPaymentProcessor, PayPalAdapter>();
```

---

## 9.3 Decorator Pattern

### Mục đích
Attach thêm responsibilities cho object một cách dynamic. Decorators cung cấp flexible alternative cho subclassing để extend functionality.

### UML Diagram

```
┌──────────────────────────┐
│     <<interface>>        │
│       IComponent         │
├──────────────────────────┤
│ + Operation(): void      │
└──────────────┬───────────┘
               △
               │
    ┌──────────┴──────────┐
    │                     │
┌───┴──────────────┐  ┌───┴──────────────────┐
│ConcreteComponent │  │   BaseDecorator      │
├──────────────────┤  ├──────────────────────┤
│                  │  │ - component          │───▶ IComponent
├──────────────────┤  ├──────────────────────┤
│ + Operation()    │  │ + Operation()        │
└──────────────────┘  └──────────┬───────────┘
                                 △
                                 │
                    ┌────────────┴────────────┐
                    │                         │
            ┌───────┴────────┐      ┌─────────┴──────┐
            │ DecoratorA     │      │  DecoratorB    │
            ├────────────────┤      ├────────────────┤
            │ + Operation()  │      │ + Operation()  │
            │ + AddedBehavior│      │ + AddedBehavior│
            └────────────────┘      └────────────────┘
```

### Implementation trong C#

```csharp
// Component interface
public interface INotifier
{
    void Send(string message);
}

// Concrete component
public class EmailNotifier : INotifier
{
    private readonly string _email;
    
    public EmailNotifier(string email)
    {
        _email = email;
    }
    
    public void Send(string message)
    {
        Console.WriteLine($"Sending email to {_email}: {message}");
    }
}

// Base decorator
public abstract class NotifierDecorator : INotifier
{
    protected readonly INotifier _wrappee;
    
    protected NotifierDecorator(INotifier notifier)
    {
        _wrappee = notifier;
    }
    
    public virtual void Send(string message)
    {
        _wrappee.Send(message);
    }
}

// Concrete decorators
public class SmsNotifierDecorator : NotifierDecorator
{
    private readonly string _phoneNumber;
    
    public SmsNotifierDecorator(INotifier notifier, string phoneNumber) 
        : base(notifier)
    {
        _phoneNumber = phoneNumber;
    }
    
    public override void Send(string message)
    {
        base.Send(message);
        SendSms(message);
    }
    
    private void SendSms(string message)
    {
        Console.WriteLine($"Sending SMS to {_phoneNumber}: {message}");
    }
}

public class SlackNotifierDecorator : NotifierDecorator
{
    private readonly string _slackChannel;
    
    public SlackNotifierDecorator(INotifier notifier, string slackChannel) 
        : base(notifier)
    {
        _slackChannel = slackChannel;
    }
    
    public override void Send(string message)
    {
        base.Send(message);
        SendSlackMessage(message);
    }
    
    private void SendSlackMessage(string message)
    {
        Console.WriteLine($"Sending Slack message to #{_slackChannel}: {message}");
    }
}

public class LoggingNotifierDecorator : NotifierDecorator
{
    private readonly ILogger _logger;
    
    public LoggingNotifierDecorator(INotifier notifier, ILogger logger) 
        : base(notifier)
    {
        _logger = logger;
    }
    
    public override void Send(string message)
    {
        _logger.LogInformation($"Sending notification: {message}");
        base.Send(message);
        _logger.LogInformation("Notification sent successfully");
    }
}

// Usage - stack decorators
INotifier notifier = new EmailNotifier("user@example.com");

// Add SMS notification
notifier = new SmsNotifierDecorator(notifier, "+1234567890");

// Add Slack notification
notifier = new SlackNotifierDecorator(notifier, "alerts");

// Add logging
notifier = new LoggingNotifierDecorator(notifier, logger);

// Send notification - goes through all decorators
notifier.Send("System alert: High CPU usage detected");

// Output:
// [INFO] Sending notification: System alert: High CPU usage detected
// Sending email to user@example.com: System alert: High CPU usage detected
// Sending SMS to +1234567890: System alert: High CPU usage detected
// Sending Slack message to #alerts: System alert: High CPU usage detected
// [INFO] Notification sent successfully
```

### Decorator trong .NET

```csharp
// Stream decorators in .NET
using var fileStream = new FileStream("data.txt", FileMode.Open);
using var bufferedStream = new BufferedStream(fileStream);
using var gzipStream = new GZipStream(bufferedStream, CompressionMode.Decompress);
using var reader = new StreamReader(gzipStream);

string content = reader.ReadToEnd();
```

---

## 9.4 Facade Pattern

### Mục đích
Cung cấp unified interface cho một set of interfaces trong subsystem. Facade định nghĩa higher-level interface giúp subsystem dễ sử dụng hơn.

### UML Diagram

```
                              ┌────────────────────────────────────────────┐
                              │              Facade                         │
     ┌───────────┐            ├────────────────────────────────────────────┤
     │  Client   │───────────▶│ + SimpleOperation(): Result                │
     └───────────┘            │                                            │
                              │   // Internally coordinates:               │
                              │   // - SubsystemA                          │
                              │   // - SubsystemB                          │
                              │   // - SubsystemC                          │
                              └──────────────────┬─────────────────────────┘
                                                 │
                        ┌────────────────────────┼────────────────────────┐
                        │                        │                        │
                        ▼                        ▼                        ▼
                ┌───────────────┐      ┌───────────────┐      ┌───────────────┐
                │  SubsystemA   │      │  SubsystemB   │      │  SubsystemC   │
                ├───────────────┤      ├───────────────┤      ├───────────────┤
                │ + OperationA1 │      │ + OperationB1 │      │ + OperationC1 │
                │ + OperationA2 │      │ + OperationB2 │      │ + OperationC2 │
                └───────────────┘      └───────────────┘      └───────────────┘
```

### Implementation trong C#

```csharp
// Complex subsystem classes
public class InventoryService
{
    public bool CheckStock(string productId, int quantity)
    {
        Console.WriteLine($"Checking stock for product {productId}");
        return true; // Simplified
    }
    
    public void ReserveStock(string productId, int quantity)
    {
        Console.WriteLine($"Reserving {quantity} units of {productId}");
    }
    
    public void ReleaseStock(string productId, int quantity)
    {
        Console.WriteLine($"Releasing {quantity} units of {productId}");
    }
}

public class PaymentService
{
    public bool ValidatePaymentMethod(string cardNumber)
    {
        Console.WriteLine($"Validating payment method");
        return true;
    }
    
    public string ChargePayment(decimal amount, string cardNumber)
    {
        Console.WriteLine($"Charging {amount:C}");
        return Guid.NewGuid().ToString();
    }
    
    public void RefundPayment(string transactionId)
    {
        Console.WriteLine($"Refunding transaction {transactionId}");
    }
}

public class ShippingService
{
    public decimal CalculateShippingCost(string address, decimal weight)
    {
        Console.WriteLine("Calculating shipping cost");
        return 9.99m;
    }
    
    public string CreateShipment(string orderId, string address)
    {
        Console.WriteLine($"Creating shipment for order {orderId}");
        return $"SHIP-{Guid.NewGuid():N}".Substring(0, 15);
    }
}

public class NotificationService
{
    public void SendOrderConfirmation(string email, string orderId)
    {
        Console.WriteLine($"Sending confirmation to {email} for order {orderId}");
    }
    
    public void SendShippingNotification(string email, string trackingNumber)
    {
        Console.WriteLine($"Sending shipping notification to {email}");
    }
}

// Facade - simplifies complex interactions
public class OrderFacade
{
    private readonly InventoryService _inventory;
    private readonly PaymentService _payment;
    private readonly ShippingService _shipping;
    private readonly NotificationService _notification;
    
    public OrderFacade(
        InventoryService inventory,
        PaymentService payment,
        ShippingService shipping,
        NotificationService notification)
    {
        _inventory = inventory;
        _payment = payment;
        _shipping = shipping;
        _notification = notification;
    }
    
    // Simple interface for complex operation
    public OrderResult PlaceOrder(OrderRequest request)
    {
        Console.WriteLine("=== Starting Order Process ===");
        
        // Step 1: Check inventory
        foreach (var item in request.Items)
        {
            if (!_inventory.CheckStock(item.ProductId, item.Quantity))
            {
                return OrderResult.Failed("Item out of stock");
            }
        }
        
        // Step 2: Reserve inventory
        foreach (var item in request.Items)
        {
            _inventory.ReserveStock(item.ProductId, item.Quantity);
        }
        
        // Step 3: Calculate totals
        var shippingCost = _shipping.CalculateShippingCost(
            request.ShippingAddress, 
            request.TotalWeight);
        var totalAmount = request.SubTotal + shippingCost;
        
        // Step 4: Process payment
        if (!_payment.ValidatePaymentMethod(request.CardNumber))
        {
            ReleaseInventory(request.Items);
            return OrderResult.Failed("Invalid payment method");
        }
        
        string transactionId;
        try
        {
            transactionId = _payment.ChargePayment(totalAmount, request.CardNumber);
        }
        catch (Exception)
        {
            ReleaseInventory(request.Items);
            return OrderResult.Failed("Payment failed");
        }
        
        // Step 5: Create shipment
        var orderId = GenerateOrderId();
        var trackingNumber = _shipping.CreateShipment(orderId, request.ShippingAddress);
        
        // Step 6: Send notifications
        _notification.SendOrderConfirmation(request.CustomerEmail, orderId);
        
        Console.WriteLine("=== Order Complete ===");
        
        return OrderResult.Success(orderId, transactionId, trackingNumber);
    }
    
    private void ReleaseInventory(List<OrderItem> items)
    {
        foreach (var item in items)
        {
            _inventory.ReleaseStock(item.ProductId, item.Quantity);
        }
    }
    
    private string GenerateOrderId() => $"ORD-{DateTime.Now:yyyyMMdd}-{Guid.NewGuid():N}".Substring(0, 20);
}

// Client code - simple interaction
var facade = new OrderFacade(
    new InventoryService(),
    new PaymentService(),
    new ShippingService(),
    new NotificationService());

var result = facade.PlaceOrder(new OrderRequest
{
    Items = new List<OrderItem> 
    { 
        new("PROD-1", 2),
        new("PROD-2", 1)
    },
    ShippingAddress = "123 Main St",
    CustomerEmail = "customer@example.com",
    CardNumber = "4111111111111111",
    SubTotal = 99.99m,
    TotalWeight = 2.5m
});

if (result.IsSuccess)
{
    Console.WriteLine($"Order placed! ID: {result.OrderId}");
}
```

---

## 9.5 Proxy Pattern

### Mục đích
Cung cấp surrogate hoặc placeholder cho object khác để kiểm soát access đến object đó.

### Các loại Proxy

```
┌─────────────────────────────────────────────────────────────────┐
│                       PROXY TYPES                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Virtual Proxy     Lazy initialization                         │
│                     Tạo expensive object khi cần                │
│                                                                 │
│   Protection Proxy  Access control                              │
│                     Kiểm tra quyền trước khi access             │
│                                                                 │
│   Remote Proxy      Local representation of remote object       │
│                     Như WCF/gRPC client                         │
│                                                                 │
│   Caching Proxy     Cache results                               │
│                     Tránh gọi lại operations tốn kém            │
│                                                                 │
│   Logging Proxy     Log all requests                            │
│                     Tracking và debugging                        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### UML Diagram

```
              ┌─────────────────────────┐
              │     <<interface>>       │
              │       ISubject          │
              ├─────────────────────────┤
              │ + Request(): void       │
              └───────────┬─────────────┘
                          △
                          │
           ┌──────────────┴──────────────┐
           │                             │
   ┌───────┴───────┐           ┌─────────┴─────────┐
   │  RealSubject  │           │      Proxy        │
   ├───────────────┤           ├───────────────────┤
   │               │◀──────────│ - realSubject     │
   ├───────────────┤    uses   ├───────────────────┤
   │ + Request()   │           │ + Request()       │
   └───────────────┘           │   // Check access │
                               │   // Log          │
                               │   // Delegate     │
                               └───────────────────┘
```

### Implementation trong C#

```csharp
// Subject interface
public interface IDocumentService
{
    Document GetDocument(string id);
    void SaveDocument(Document document);
    void DeleteDocument(string id);
}

// Real subject
public class DocumentService : IDocumentService
{
    private readonly IDocumentRepository _repository;
    
    public DocumentService(IDocumentRepository repository)
    {
        _repository = repository;
    }
    
    public Document GetDocument(string id)
    {
        return _repository.GetById(id);
    }
    
    public void SaveDocument(Document document)
    {
        _repository.Save(document);
    }
    
    public void DeleteDocument(string id)
    {
        _repository.Delete(id);
    }
}

// Protection Proxy - Access Control
public class SecureDocumentProxy : IDocumentService
{
    private readonly IDocumentService _realService;
    private readonly ICurrentUser _currentUser;
    
    public SecureDocumentProxy(IDocumentService realService, ICurrentUser currentUser)
    {
        _realService = realService;
        _currentUser = currentUser;
    }
    
    public Document GetDocument(string id)
    {
        var document = _realService.GetDocument(id);
        
        if (!CanAccess(document))
        {
            throw new UnauthorizedAccessException("You don't have access to this document");
        }
        
        return document;
    }
    
    public void SaveDocument(Document document)
    {
        if (!CanEdit(document))
        {
            throw new UnauthorizedAccessException("You don't have edit permissions");
        }
        
        _realService.SaveDocument(document);
    }
    
    public void DeleteDocument(string id)
    {
        if (!_currentUser.IsAdmin)
        {
            throw new UnauthorizedAccessException("Only admins can delete documents");
        }
        
        _realService.DeleteDocument(id);
    }
    
    private bool CanAccess(Document doc) => 
        doc.IsPublic || doc.OwnerId == _currentUser.Id || _currentUser.IsAdmin;
        
    private bool CanEdit(Document doc) => 
        doc.OwnerId == _currentUser.Id || _currentUser.IsAdmin;
}

// Caching Proxy
public class CachingDocumentProxy : IDocumentService
{
    private readonly IDocumentService _realService;
    private readonly IMemoryCache _cache;
    private readonly TimeSpan _cacheDuration = TimeSpan.FromMinutes(5);
    
    public CachingDocumentProxy(IDocumentService realService, IMemoryCache cache)
    {
        _realService = realService;
        _cache = cache;
    }
    
    public Document GetDocument(string id)
    {
        var cacheKey = $"document:{id}";
        
        if (_cache.TryGetValue(cacheKey, out Document cachedDoc))
        {
            Console.WriteLine($"Cache hit for document {id}");
            return cachedDoc;
        }
        
        Console.WriteLine($"Cache miss for document {id}");
        var document = _realService.GetDocument(id);
        
        _cache.Set(cacheKey, document, _cacheDuration);
        
        return document;
    }
    
    public void SaveDocument(Document document)
    {
        _realService.SaveDocument(document);
        
        // Invalidate cache
        var cacheKey = $"document:{document.Id}";
        _cache.Remove(cacheKey);
    }
    
    public void DeleteDocument(string id)
    {
        _realService.DeleteDocument(id);
        
        // Invalidate cache
        var cacheKey = $"document:{id}";
        _cache.Remove(cacheKey);
    }
}

// Logging Proxy
public class LoggingDocumentProxy : IDocumentService
{
    private readonly IDocumentService _realService;
    private readonly ILogger<LoggingDocumentProxy> _logger;
    
    public LoggingDocumentProxy(IDocumentService realService, ILogger<LoggingDocumentProxy> logger)
    {
        _realService = realService;
        _logger = logger;
    }
    
    public Document GetDocument(string id)
    {
        _logger.LogInformation("Getting document {DocumentId}", id);
        var stopwatch = Stopwatch.StartNew();
        
        try
        {
            var document = _realService.GetDocument(id);
            
            _logger.LogInformation(
                "Retrieved document {DocumentId} in {ElapsedMs}ms", 
                id, 
                stopwatch.ElapsedMilliseconds);
                
            return document;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting document {DocumentId}", id);
            throw;
        }
    }
    
    public void SaveDocument(Document document)
    {
        _logger.LogInformation("Saving document {DocumentId}", document.Id);
        _realService.SaveDocument(document);
        _logger.LogInformation("Document {DocumentId} saved", document.Id);
    }
    
    public void DeleteDocument(string id)
    {
        _logger.LogInformation("Deleting document {DocumentId}", id);
        _realService.DeleteDocument(id);
        _logger.LogInformation("Document {DocumentId} deleted", id);
    }
}

// Stack proxies using DI
services.AddScoped<DocumentService>();
services.AddScoped<IDocumentService>(sp =>
{
    var realService = sp.GetRequiredService<DocumentService>();
    var currentUser = sp.GetRequiredService<ICurrentUser>();
    var cache = sp.GetRequiredService<IMemoryCache>();
    var logger = sp.GetRequiredService<ILogger<LoggingDocumentProxy>>();
    
    // Stack: Logging -> Caching -> Security -> Real Service
    IDocumentService service = realService;
    service = new SecureDocumentProxy(service, currentUser);
    service = new CachingDocumentProxy(service, cache);
    service = new LoggingDocumentProxy(service, logger);
    
    return service;
});
```

---

## 9.6 Composite Pattern

### Mục đích
Compose objects thành tree structures để đại diện part-whole hierarchies. Composite cho phép clients xử lý individual objects và compositions of objects một cách đồng nhất.

### UML Diagram

```
                    ┌─────────────────────────┐
                    │     <<interface>>       │
                    │       Component         │
                    ├─────────────────────────┤
                    │ + Operation(): void     │
                    │ + Add(Component): void  │
                    │ + Remove(Component)     │
                    │ + GetChild(int): Comp   │
                    └───────────┬─────────────┘
                                △
                                │
               ┌────────────────┴────────────────┐
               │                                 │
       ┌───────┴───────┐               ┌─────────┴─────────┐
       │     Leaf      │               │    Composite      │
       ├───────────────┤               ├───────────────────┤
       │               │               │ - children: List  │
       ├───────────────┤               ├───────────────────┤
       │ + Operation() │               │ + Operation()     │───▶ foreach child
       └───────────────┘               │ + Add(Component)  │      child.Operation()
                                       │ + Remove(Comp)    │
                                       │ + GetChild(int)   │
                                       └───────────────────┘
```

### Implementation trong C#

```csharp
// Component interface
public interface IFileSystemItem
{
    string Name { get; }
    long GetSize();
    void Display(int depth = 0);
}

// Leaf
public class File : IFileSystemItem
{
    public string Name { get; }
    public long Size { get; }
    
    public File(string name, long size)
    {
        Name = name;
        Size = size;
    }
    
    public long GetSize() => Size;
    
    public void Display(int depth = 0)
    {
        Console.WriteLine($"{new string(' ', depth * 2)}📄 {Name} ({FormatSize(Size)})");
    }
    
    private string FormatSize(long bytes)
    {
        string[] sizes = { "B", "KB", "MB", "GB" };
        int order = 0;
        double size = bytes;
        while (size >= 1024 && order < sizes.Length - 1)
        {
            order++;
            size /= 1024;
        }
        return $"{size:0.##} {sizes[order]}";
    }
}

// Composite
public class Directory : IFileSystemItem
{
    public string Name { get; }
    private readonly List<IFileSystemItem> _children = new();
    
    public Directory(string name)
    {
        Name = name;
    }
    
    public void Add(IFileSystemItem item)
    {
        _children.Add(item);
    }
    
    public void Remove(IFileSystemItem item)
    {
        _children.Remove(item);
    }
    
    public long GetSize()
    {
        return _children.Sum(child => child.GetSize());
    }
    
    public void Display(int depth = 0)
    {
        Console.WriteLine($"{new string(' ', depth * 2)}📁 {Name}/");
        foreach (var child in _children)
        {
            child.Display(depth + 1);
        }
    }
}

// Usage
var root = new Directory("project");

var src = new Directory("src");
src.Add(new File("Program.cs", 1024));
src.Add(new File("Startup.cs", 2048));

var models = new Directory("Models");
models.Add(new File("User.cs", 512));
models.Add(new File("Order.cs", 768));
src.Add(models);

var tests = new Directory("tests");
tests.Add(new File("UserTests.cs", 1536));
tests.Add(new File("OrderTests.cs", 2048));

root.Add(src);
root.Add(tests);
root.Add(new File("README.md", 256));
root.Add(new File(".gitignore", 128));

// Display tree
root.Display();
Console.WriteLine($"\nTotal size: {root.GetSize()} bytes");

/* Output:
📁 project/
  📁 src/
    📄 Program.cs (1 KB)
    📄 Startup.cs (2 KB)
    📁 Models/
      📄 User.cs (512 B)
      📄 Order.cs (768 B)
  📁 tests/
    📄 UserTests.cs (1.5 KB)
    📄 OrderTests.cs (2 KB)
  📄 README.md (256 B)
  📄 .gitignore (128 B)

Total size: 8320 bytes
*/
```

---

## 9.7 Bridge Pattern

### Mục đích
Tách abstraction khỏi implementation để cả hai có thể thay đổi độc lập.

### UML Diagram

```
         ┌──────────────────────┐
         │     Abstraction      │              ┌────────────────────┐
         ├──────────────────────┤              │   <<interface>>    │
         │ # impl: IImplementor │─────────────▶│   IImplementor     │
         ├──────────────────────┤              ├────────────────────┤
         │ + Operation()        │              │ + OperationImpl()  │
         └──────────┬───────────┘              └─────────┬──────────┘
                    △                                    △
                    │                                    │
         ┌──────────┴───────────┐          ┌─────────────┴─────────────┐
         │  RefinedAbstraction  │          │                           │
         ├──────────────────────┤   ┌──────┴───────┐    ┌──────────────┴──┐
         │ + Operation()        │   │ ConcreteImplA│    │  ConcreteImplB  │
         └──────────────────────┘   └──────────────┘    └─────────────────┘
```

### Implementation trong C#

```csharp
// Implementor interface
public interface IMessageSender
{
    void SendMessage(string message);
}

// Concrete implementors
public class EmailSender : IMessageSender
{
    private readonly string _smtpServer;
    
    public EmailSender(string smtpServer)
    {
        _smtpServer = smtpServer;
    }
    
    public void SendMessage(string message)
    {
        Console.WriteLine($"[EMAIL via {_smtpServer}] {message}");
    }
}

public class SmsSender : IMessageSender
{
    private readonly string _gateway;
    
    public SmsSender(string gateway)
    {
        _gateway = gateway;
    }
    
    public void SendMessage(string message)
    {
        Console.WriteLine($"[SMS via {_gateway}] {message}");
    }
}

public class PushNotificationSender : IMessageSender
{
    public void SendMessage(string message)
    {
        Console.WriteLine($"[PUSH] {message}");
    }
}

// Abstraction
public abstract class Notification
{
    protected readonly IMessageSender _sender;
    
    protected Notification(IMessageSender sender)
    {
        _sender = sender;
    }
    
    public abstract void Send(string recipient, string message);
}

// Refined abstractions
public class AlertNotification : Notification
{
    public AlertNotification(IMessageSender sender) : base(sender) { }
    
    public override void Send(string recipient, string message)
    {
        var formattedMessage = $"🚨 ALERT for {recipient}: {message}";
        _sender.SendMessage(formattedMessage);
    }
}

public class ReminderNotification : Notification
{
    public ReminderNotification(IMessageSender sender) : base(sender) { }
    
    public override void Send(string recipient, string message)
    {
        var formattedMessage = $"⏰ Reminder for {recipient}: {message}";
        _sender.SendMessage(formattedMessage);
    }
}

public class PromotionalNotification : Notification
{
    public PromotionalNotification(IMessageSender sender) : base(sender) { }
    
    public override void Send(string recipient, string message)
    {
        var formattedMessage = $"🎉 Special offer for {recipient}: {message}";
        _sender.SendMessage(formattedMessage);
    }
}

// Usage - any abstraction can use any implementation
var emailSender = new EmailSender("smtp.company.com");
var smsSender = new SmsSender("twilio");
var pushSender = new PushNotificationSender();

// Alert via email
var emailAlert = new AlertNotification(emailSender);
emailAlert.Send("admin@company.com", "Server CPU at 95%");

// Alert via SMS
var smsAlert = new AlertNotification(smsSender);
smsAlert.Send("+1234567890", "Server CPU at 95%");

// Reminder via push notification
var pushReminder = new ReminderNotification(pushSender);
pushReminder.Send("user123", "Meeting in 15 minutes");

// Promotional via email
var emailPromo = new PromotionalNotification(emailSender);
emailPromo.Send("customer@example.com", "50% off this weekend!");
```

---

## 9.8 So sánh Structural Patterns

```
┌────────────────────────────────────────────────────────────────────────────┐
│                    STRUCTURAL PATTERNS COMPARISON                           │
├──────────────────┬─────────────────────────────────────────────────────────┤
│ Pattern          │ Use When                                                │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Adapter          │ Need to use existing class with incompatible interface  │
│                  │ Integrate legacy code or third-party libraries          │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Bridge           │ Abstraction and implementation vary independently       │
│                  │ Avoid permanent binding between them                    │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Composite        │ Tree structure of objects                               │
│                  │ Treat individual and composite objects uniformly        │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Decorator        │ Add responsibilities dynamically                        │
│                  │ Extension by subclassing impractical                    │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Facade           │ Simple interface to complex subsystem                   │
│                  │ Decouple subsystem from clients                         │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Flyweight        │ Large number of similar objects                         │
│                  │ Storage costs are high                                  │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Proxy            │ Control access to an object                             │
│                  │ Add layer of indirection (lazy load, cache, security)   │
└──────────────────┴─────────────────────────────────────────────────────────┘
```

## 9.9 Câu hỏi ôn tập

1. Adapter và Bridge khác nhau như thế nào?
2. Khi nào dùng Decorator thay vì inheritance?
3. Facade có phá vỡ Single Responsibility không?
4. Cho ví dụ thực tế về Composite pattern?
5. Các loại Proxy khác nhau như thế nào?

---
**Tiếp theo**: [Chương 10: Behavioral Patterns](./03-behavioral-patterns.md)
