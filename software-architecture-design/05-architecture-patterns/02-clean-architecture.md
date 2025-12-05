# Chương 12: Clean Architecture

## 12.1 Tổng quan

**Clean Architecture** (hay còn gọi là Onion Architecture, Hexagonal Architecture, Ports and Adapters) là kiến trúc đặt Domain/Business Logic ở trung tâm, độc lập với frameworks, UI, và database.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CLEAN ARCHITECTURE                                 │
│                            (The Onion)                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│         External                                                            │
│    ┌─────────────────────────────────────────────────────────────┐          │
│    │                    INFRASTRUCTURE                           │          │
│    │    (Frameworks, Drivers, DB, External Services)             │          │
│    │  ┌─────────────────────────────────────────────────────┐    │          │
│    │  │                    INTERFACE ADAPTERS                │    │          │
│    │  │       (Controllers, Gateways, Presenters)            │    │          │
│    │  │  ┌─────────────────────────────────────────────┐     │    │          │
│    │  │  │              APPLICATION                     │     │    │          │
│    │  │  │       (Use Cases, Application Services)      │     │    │          │
│    │  │  │  ┌─────────────────────────────────────┐     │     │    │          │
│    │  │  │  │            DOMAIN                   │     │     │    │          │
│    │  │  │  │    (Entities, Value Objects,        │     │     │    │          │
│    │  │  │  │     Domain Services, Events)        │     │     │    │          │
│    │  │  │  │                                     │     │     │    │          │
│    │  │  │  └─────────────────────────────────────┘     │     │    │          │
│    │  │  └─────────────────────────────────────────────┘     │    │          │
│    │  └─────────────────────────────────────────────────────┘    │          │
│    └─────────────────────────────────────────────────────────────┘          │
│         Internal                                                            │
│                                                                             │
│    DEPENDENCY RULE: Dependencies point INWARD                               │
│    Inner circles know NOTHING about outer circles                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 12.2 The Dependency Rule

```
┌─────────────────────────────────────────────────────────────────┐
│                    THE DEPENDENCY RULE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   "Source code dependencies must point only INWARD,            │
│    toward higher-level policies."                               │
│                                                                 │
│   ✅ Infrastructure → Application → Domain                      │
│   ❌ Domain → Application → Infrastructure                      │
│                                                                 │
│   Domain Layer:                                                 │
│   - Không biết gì về Application, Infrastructure                │
│   - Không có dependencies đến bất kỳ framework nào              │
│   - Pure C# classes                                             │
│                                                                 │
│   Application Layer:                                            │
│   - Biết về Domain                                              │
│   - Không biết về Infrastructure                                │
│   - Định nghĩa interfaces (ports) mà Infrastructure implement   │
│                                                                 │
│   Infrastructure Layer:                                         │
│   - Implements interfaces từ Application                        │
│   - Contains all external concerns                              │
│   - Depends on frameworks và libraries                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 12.3 Project Structure

```
Solution/
├── src/
│   ├── MyApp.Domain/                        # CORE - Innermost
│   │   ├── Entities/
│   │   │   ├── Order.cs
│   │   │   ├── OrderItem.cs
│   │   │   └── Customer.cs
│   │   ├── ValueObjects/
│   │   │   ├── Money.cs
│   │   │   ├── Address.cs
│   │   │   └── Email.cs
│   │   ├── Enums/
│   │   │   └── OrderStatus.cs
│   │   ├── Events/
│   │   │   ├── OrderCreatedEvent.cs
│   │   │   └── OrderShippedEvent.cs
│   │   ├── Exceptions/
│   │   │   └── DomainException.cs
│   │   └── Interfaces/                      # Domain Services interfaces
│   │       └── IDomainEventDispatcher.cs
│   │
│   ├── MyApp.Application/                   # Use Cases
│   │   ├── Common/
│   │   │   ├── Interfaces/                  # Ports (defined here)
│   │   │   │   ├── IOrderRepository.cs
│   │   │   │   ├── IUnitOfWork.cs
│   │   │   │   ├── IEmailService.cs
│   │   │   │   └── IPaymentGateway.cs
│   │   │   ├── Behaviors/
│   │   │   │   ├── LoggingBehavior.cs
│   │   │   │   └── ValidationBehavior.cs
│   │   │   └── Exceptions/
│   │   │       └── ApplicationException.cs
│   │   ├── Orders/
│   │   │   ├── Commands/
│   │   │   │   ├── CreateOrder/
│   │   │   │   │   ├── CreateOrderCommand.cs
│   │   │   │   │   ├── CreateOrderCommandHandler.cs
│   │   │   │   │   └── CreateOrderCommandValidator.cs
│   │   │   │   └── CancelOrder/
│   │   │   │       └── ...
│   │   │   ├── Queries/
│   │   │   │   ├── GetOrder/
│   │   │   │   │   ├── GetOrderQuery.cs
│   │   │   │   │   ├── GetOrderQueryHandler.cs
│   │   │   │   │   └── OrderDto.cs
│   │   │   │   └── GetOrders/
│   │   │   │       └── ...
│   │   │   └── EventHandlers/
│   │   │       └── OrderCreatedEventHandler.cs
│   │   └── DependencyInjection.cs
│   │
│   ├── MyApp.Infrastructure/                # External Concerns
│   │   ├── Persistence/
│   │   │   ├── AppDbContext.cs
│   │   │   ├── Configurations/
│   │   │   │   └── OrderConfiguration.cs
│   │   │   ├── Repositories/
│   │   │   │   └── OrderRepository.cs
│   │   │   └── UnitOfWork.cs
│   │   ├── Services/
│   │   │   ├── EmailService.cs
│   │   │   └── DateTimeService.cs
│   │   ├── ExternalServices/
│   │   │   ├── StripePaymentGateway.cs
│   │   │   └── SendGridEmailService.cs
│   │   └── DependencyInjection.cs
│   │
│   └── MyApp.WebApi/                        # Presentation
│       ├── Controllers/
│       │   └── OrdersController.cs
│       ├── Filters/
│       │   └── ExceptionFilter.cs
│       ├── Middleware/
│       └── Program.cs
│
└── tests/
    ├── MyApp.Domain.Tests/
    ├── MyApp.Application.Tests/
    └── MyApp.IntegrationTests/
```

## 12.4 Domain Layer

### Entities

```csharp
namespace MyApp.Domain.Entities;

public class Order : BaseEntity, IAggregateRoot
{
    private readonly List<OrderItem> _items = new();
    
    public Guid CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public Address ShippingAddress { get; private set; }
    public Money TotalAmount { get; private set; }
    public DateTime CreatedAt { get; private set; }
    public DateTime? ShippedAt { get; private set; }
    
    public IReadOnlyList<OrderItem> Items => _items.AsReadOnly();
    
    // Private constructor for EF Core
    private Order() { }
    
    // Factory method - encapsulates creation logic
    public static Order Create(Guid customerId, Address shippingAddress)
    {
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = customerId,
            ShippingAddress = shippingAddress,
            Status = OrderStatus.Draft,
            CreatedAt = DateTime.UtcNow,
            TotalAmount = Money.Zero("USD")
        };
        
        order.AddDomainEvent(new OrderCreatedEvent(order.Id, customerId));
        
        return order;
    }
    
    // Domain behavior
    public void AddItem(Product product, int quantity)
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("Cannot add items to non-draft order");
            
        if (quantity <= 0)
            throw new DomainException("Quantity must be positive");
        
        var existingItem = _items.FirstOrDefault(i => i.ProductId == product.Id);
        
        if (existingItem != null)
        {
            existingItem.IncreaseQuantity(quantity);
        }
        else
        {
            _items.Add(OrderItem.Create(this.Id, product.Id, product.Price, quantity));
        }
        
        RecalculateTotal();
    }
    
    public void RemoveItem(Guid productId)
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("Cannot remove items from non-draft order");
            
        var item = _items.FirstOrDefault(i => i.ProductId == productId);
        
        if (item == null)
            throw new DomainException($"Item with product {productId} not found");
            
        _items.Remove(item);
        RecalculateTotal();
    }
    
    public void Submit()
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("Only draft orders can be submitted");
            
        if (!_items.Any())
            throw new DomainException("Cannot submit empty order");
            
        Status = OrderStatus.Pending;
        AddDomainEvent(new OrderSubmittedEvent(Id));
    }
    
    public void Confirm()
    {
        if (Status != OrderStatus.Pending)
            throw new DomainException("Only pending orders can be confirmed");
            
        Status = OrderStatus.Confirmed;
        AddDomainEvent(new OrderConfirmedEvent(Id));
    }
    
    public void Ship()
    {
        if (Status != OrderStatus.Confirmed)
            throw new DomainException("Only confirmed orders can be shipped");
            
        Status = OrderStatus.Shipped;
        ShippedAt = DateTime.UtcNow;
        AddDomainEvent(new OrderShippedEvent(Id));
    }
    
    public void Cancel(string reason)
    {
        if (Status == OrderStatus.Shipped || Status == OrderStatus.Delivered)
            throw new DomainException("Cannot cancel shipped or delivered order");
            
        Status = OrderStatus.Cancelled;
        AddDomainEvent(new OrderCancelledEvent(Id, reason));
    }
    
    private void RecalculateTotal()
    {
        var total = _items.Sum(item => item.GetSubtotal().Amount);
        TotalAmount = new Money(total, "USD");
    }
}

// OrderItem - Entity within Order Aggregate
public class OrderItem : BaseEntity
{
    public Guid OrderId { get; private set; }
    public Guid ProductId { get; private set; }
    public Money UnitPrice { get; private set; }
    public int Quantity { get; private set; }
    
    private OrderItem() { }
    
    public static OrderItem Create(Guid orderId, Guid productId, Money unitPrice, int quantity)
    {
        return new OrderItem
        {
            Id = Guid.NewGuid(),
            OrderId = orderId,
            ProductId = productId,
            UnitPrice = unitPrice,
            Quantity = quantity
        };
    }
    
    public void IncreaseQuantity(int amount)
    {
        if (amount <= 0)
            throw new DomainException("Amount must be positive");
            
        Quantity += amount;
    }
    
    public Money GetSubtotal() => UnitPrice * Quantity;
}
```

### Value Objects

```csharp
namespace MyApp.Domain.ValueObjects;

public record Money
{
    public decimal Amount { get; }
    public string Currency { get; }
    
    public Money(decimal amount, string currency)
    {
        if (amount < 0)
            throw new DomainException("Amount cannot be negative");
            
        if (string.IsNullOrWhiteSpace(currency))
            throw new DomainException("Currency is required");
            
        Amount = amount;
        Currency = currency.ToUpperInvariant();
    }
    
    public static Money Zero(string currency) => new(0, currency);
    
    public static Money operator +(Money a, Money b)
    {
        if (a.Currency != b.Currency)
            throw new DomainException("Cannot add money with different currencies");
            
        return new Money(a.Amount + b.Amount, a.Currency);
    }
    
    public static Money operator *(Money money, int multiplier)
    {
        return new Money(money.Amount * multiplier, money.Currency);
    }
    
    public override string ToString() => $"{Amount:N2} {Currency}";
}

public record Address
{
    public string Street { get; }
    public string City { get; }
    public string State { get; }
    public string Country { get; }
    public string ZipCode { get; }
    
    public Address(string street, string city, string state, string country, string zipCode)
    {
        if (string.IsNullOrWhiteSpace(street))
            throw new DomainException("Street is required");
        if (string.IsNullOrWhiteSpace(city))
            throw new DomainException("City is required");
        if (string.IsNullOrWhiteSpace(country))
            throw new DomainException("Country is required");
            
        Street = street;
        City = city;
        State = state;
        Country = country;
        ZipCode = zipCode;
    }
    
    public override string ToString() => $"{Street}, {City}, {State} {ZipCode}, {Country}";
}

public record Email
{
    public string Value { get; }
    
    public Email(string value)
    {
        if (string.IsNullOrWhiteSpace(value))
            throw new DomainException("Email is required");
            
        if (!IsValidEmail(value))
            throw new DomainException("Invalid email format");
            
        Value = value.ToLowerInvariant();
    }
    
    private static bool IsValidEmail(string email)
    {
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
    
    public static implicit operator string(Email email) => email.Value;
    public override string ToString() => Value;
}
```

### Domain Events

```csharp
namespace MyApp.Domain.Events;

public abstract record DomainEvent
{
    public Guid Id { get; } = Guid.NewGuid();
    public DateTime OccurredOn { get; } = DateTime.UtcNow;
}

public record OrderCreatedEvent(Guid OrderId, Guid CustomerId) : DomainEvent;
public record OrderSubmittedEvent(Guid OrderId) : DomainEvent;
public record OrderConfirmedEvent(Guid OrderId) : DomainEvent;
public record OrderShippedEvent(Guid OrderId) : DomainEvent;
public record OrderCancelledEvent(Guid OrderId, string Reason) : DomainEvent;
```

## 12.5 Application Layer

### Ports (Interfaces)

```csharp
namespace MyApp.Application.Common.Interfaces;

// Repository interface (Port)
public interface IOrderRepository
{
    Task<Order?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default);
    Task<IEnumerable<Order>> GetByCustomerIdAsync(Guid customerId, CancellationToken cancellationToken = default);
    Task<Order> AddAsync(Order order, CancellationToken cancellationToken = default);
    Task UpdateAsync(Order order, CancellationToken cancellationToken = default);
}

// Unit of Work interface
public interface IUnitOfWork
{
    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
}

// External service interfaces
public interface IEmailService
{
    Task SendOrderConfirmationAsync(Guid orderId, string customerEmail, CancellationToken cancellationToken = default);
    Task SendShippingNotificationAsync(Guid orderId, string trackingNumber, string customerEmail, CancellationToken cancellationToken = default);
}

public interface IPaymentGateway
{
    Task<PaymentResult> ProcessPaymentAsync(Guid orderId, Money amount, PaymentDetails details, CancellationToken cancellationToken = default);
    Task<RefundResult> RefundPaymentAsync(string transactionId, Money amount, CancellationToken cancellationToken = default);
}

public interface ICurrentUserService
{
    Guid UserId { get; }
    string Email { get; }
    bool IsAuthenticated { get; }
}

public interface IDateTimeService
{
    DateTime Now { get; }
    DateTime UtcNow { get; }
}
```

### Commands (Use Cases)

```csharp
namespace MyApp.Application.Orders.Commands.CreateOrder;

// Command
public record CreateOrderCommand : IRequest<Guid>
{
    public Guid CustomerId { get; init; }
    public AddressDto ShippingAddress { get; init; }
    public List<OrderItemDto> Items { get; init; } = new();
}

public record AddressDto(
    string Street,
    string City,
    string State,
    string Country,
    string ZipCode
);

public record OrderItemDto(
    Guid ProductId,
    int Quantity
);

// Validator
public class CreateOrderCommandValidator : AbstractValidator<CreateOrderCommand>
{
    public CreateOrderCommandValidator()
    {
        RuleFor(x => x.CustomerId)
            .NotEmpty()
            .WithMessage("Customer ID is required");
            
        RuleFor(x => x.ShippingAddress)
            .NotNull()
            .WithMessage("Shipping address is required");
            
        RuleFor(x => x.ShippingAddress.Street)
            .NotEmpty()
            .When(x => x.ShippingAddress != null);
            
        RuleFor(x => x.ShippingAddress.City)
            .NotEmpty()
            .When(x => x.ShippingAddress != null);
            
        RuleFor(x => x.Items)
            .NotEmpty()
            .WithMessage("Order must have at least one item");
            
        RuleForEach(x => x.Items).ChildRules(item =>
        {
            item.RuleFor(x => x.ProductId).NotEmpty();
            item.RuleFor(x => x.Quantity).GreaterThan(0);
        });
    }
}

// Handler
public class CreateOrderCommandHandler : IRequestHandler<CreateOrderCommand, Guid>
{
    private readonly IOrderRepository _orderRepository;
    private readonly IProductRepository _productRepository;
    private readonly ICustomerRepository _customerRepository;
    private readonly IUnitOfWork _unitOfWork;
    private readonly ILogger<CreateOrderCommandHandler> _logger;
    
    public CreateOrderCommandHandler(
        IOrderRepository orderRepository,
        IProductRepository productRepository,
        ICustomerRepository customerRepository,
        IUnitOfWork unitOfWork,
        ILogger<CreateOrderCommandHandler> logger)
    {
        _orderRepository = orderRepository;
        _productRepository = productRepository;
        _customerRepository = customerRepository;
        _unitOfWork = unitOfWork;
        _logger = logger;
    }
    
    public async Task<Guid> Handle(CreateOrderCommand request, CancellationToken cancellationToken)
    {
        // Verify customer exists
        var customer = await _customerRepository.GetByIdAsync(request.CustomerId, cancellationToken);
        if (customer == null)
            throw new NotFoundException(nameof(Customer), request.CustomerId);
        
        // Create shipping address value object
        var shippingAddress = new Address(
            request.ShippingAddress.Street,
            request.ShippingAddress.City,
            request.ShippingAddress.State,
            request.ShippingAddress.Country,
            request.ShippingAddress.ZipCode
        );
        
        // Create order
        var order = Order.Create(request.CustomerId, shippingAddress);
        
        // Add items
        foreach (var itemDto in request.Items)
        {
            var product = await _productRepository.GetByIdAsync(itemDto.ProductId, cancellationToken);
            if (product == null)
                throw new NotFoundException(nameof(Product), itemDto.ProductId);
                
            order.AddItem(product, itemDto.Quantity);
        }
        
        // Submit order
        order.Submit();
        
        // Persist
        await _orderRepository.AddAsync(order, cancellationToken);
        await _unitOfWork.SaveChangesAsync(cancellationToken);
        
        _logger.LogInformation("Order {OrderId} created for customer {CustomerId}", 
            order.Id, request.CustomerId);
        
        return order.Id;
    }
}
```

### Queries

```csharp
namespace MyApp.Application.Orders.Queries.GetOrder;

// Query
public record GetOrderQuery(Guid OrderId) : IRequest<OrderDto>;

// DTO
public record OrderDto
{
    public Guid Id { get; init; }
    public Guid CustomerId { get; init; }
    public string Status { get; init; }
    public string ShippingAddress { get; init; }
    public decimal TotalAmount { get; init; }
    public string Currency { get; init; }
    public DateTime CreatedAt { get; init; }
    public DateTime? ShippedAt { get; init; }
    public List<OrderItemDto> Items { get; init; } = new();
}

public record OrderItemDto
{
    public Guid ProductId { get; init; }
    public string ProductName { get; init; }
    public decimal UnitPrice { get; init; }
    public int Quantity { get; init; }
    public decimal Subtotal { get; init; }
}

// Handler
public class GetOrderQueryHandler : IRequestHandler<GetOrderQuery, OrderDto>
{
    private readonly IOrderRepository _orderRepository;
    
    public GetOrderQueryHandler(IOrderRepository orderRepository)
    {
        _orderRepository = orderRepository;
    }
    
    public async Task<OrderDto> Handle(GetOrderQuery request, CancellationToken cancellationToken)
    {
        var order = await _orderRepository.GetByIdAsync(request.OrderId, cancellationToken);
        
        if (order == null)
            throw new NotFoundException(nameof(Order), request.OrderId);
        
        return new OrderDto
        {
            Id = order.Id,
            CustomerId = order.CustomerId,
            Status = order.Status.ToString(),
            ShippingAddress = order.ShippingAddress.ToString(),
            TotalAmount = order.TotalAmount.Amount,
            Currency = order.TotalAmount.Currency,
            CreatedAt = order.CreatedAt,
            ShippedAt = order.ShippedAt,
            Items = order.Items.Select(item => new OrderItemDto
            {
                ProductId = item.ProductId,
                ProductName = "TODO: Eager load",
                UnitPrice = item.UnitPrice.Amount,
                Quantity = item.Quantity,
                Subtotal = item.GetSubtotal().Amount
            }).ToList()
        };
    }
}
```

## 12.6 Infrastructure Layer (Adapters)

```csharp
namespace MyApp.Infrastructure.Persistence.Repositories;

// Adapter - implements Port from Application layer
public class OrderRepository : IOrderRepository
{
    private readonly AppDbContext _context;
    
    public OrderRepository(AppDbContext context)
    {
        _context = context;
    }
    
    public async Task<Order?> GetByIdAsync(Guid id, CancellationToken cancellationToken = default)
    {
        return await _context.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == id, cancellationToken);
    }
    
    public async Task<IEnumerable<Order>> GetByCustomerIdAsync(Guid customerId, CancellationToken cancellationToken = default)
    {
        return await _context.Orders
            .Include(o => o.Items)
            .Where(o => o.CustomerId == customerId)
            .OrderByDescending(o => o.CreatedAt)
            .ToListAsync(cancellationToken);
    }
    
    public async Task<Order> AddAsync(Order order, CancellationToken cancellationToken = default)
    {
        await _context.Orders.AddAsync(order, cancellationToken);
        return order;
    }
    
    public Task UpdateAsync(Order order, CancellationToken cancellationToken = default)
    {
        _context.Orders.Update(order);
        return Task.CompletedTask;
    }
}

// External service adapter
namespace MyApp.Infrastructure.ExternalServices;

public class SendGridEmailService : IEmailService
{
    private readonly ISendGridClient _client;
    private readonly ILogger<SendGridEmailService> _logger;
    private readonly EmailSettings _settings;
    
    public SendGridEmailService(
        ISendGridClient client,
        IOptions<EmailSettings> settings,
        ILogger<SendGridEmailService> logger)
    {
        _client = client;
        _settings = settings.Value;
        _logger = logger;
    }
    
    public async Task SendOrderConfirmationAsync(
        Guid orderId, 
        string customerEmail, 
        CancellationToken cancellationToken = default)
    {
        var message = new SendGridMessage
        {
            From = new EmailAddress(_settings.FromEmail, _settings.FromName),
            Subject = $"Order Confirmation - #{orderId}",
            HtmlContent = $"<h1>Thank you for your order!</h1><p>Order ID: {orderId}</p>"
        };
        message.AddTo(customerEmail);
        
        var response = await _client.SendEmailAsync(message, cancellationToken);
        
        if (!response.IsSuccessStatusCode)
        {
            _logger.LogError("Failed to send order confirmation email for order {OrderId}", orderId);
        }
    }
    
    public async Task SendShippingNotificationAsync(
        Guid orderId, 
        string trackingNumber, 
        string customerEmail, 
        CancellationToken cancellationToken = default)
    {
        var message = new SendGridMessage
        {
            From = new EmailAddress(_settings.FromEmail, _settings.FromName),
            Subject = $"Your Order Has Shipped - #{orderId}",
            HtmlContent = $"<h1>Your order is on its way!</h1><p>Tracking: {trackingNumber}</p>"
        };
        message.AddTo(customerEmail);
        
        await _client.SendEmailAsync(message, cancellationToken);
    }
}
```

## 12.7 Dependency Injection Setup

```csharp
// MyApp.Application/DependencyInjection.cs
namespace MyApp.Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        // MediatR
        services.AddMediatR(cfg => 
            cfg.RegisterServicesFromAssembly(typeof(DependencyInjection).Assembly));
        
        // Validators
        services.AddValidatorsFromAssembly(typeof(DependencyInjection).Assembly);
        
        // Pipeline behaviors
        services.AddTransient(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
        services.AddTransient(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
        
        return services;
    }
}

// MyApp.Infrastructure/DependencyInjection.cs
namespace MyApp.Infrastructure;

public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services,
        IConfiguration configuration)
    {
        // Database
        services.AddDbContext<AppDbContext>(options =>
            options.UseSqlServer(configuration.GetConnectionString("Default")));
        
        // Repositories
        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<ICustomerRepository, CustomerRepository>();
        services.AddScoped<IProductRepository, ProductRepository>();
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        
        // External services
        services.Configure<EmailSettings>(configuration.GetSection("Email"));
        services.AddScoped<IEmailService, SendGridEmailService>();
        services.AddScoped<IPaymentGateway, StripePaymentGateway>();
        
        // Other services
        services.AddScoped<IDateTimeService, DateTimeService>();
        services.AddScoped<ICurrentUserService, CurrentUserService>();
        
        return services;
    }
}

// MyApp.WebApi/Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddApplication();
builder.Services.AddInfrastructure(builder.Configuration);
builder.Services.AddControllers();

var app = builder.Build();
```

## 12.8 Clean Architecture vs Layered Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           COMPARISON                                         │
├────────────────────────────────┬────────────────────────────────────────────┤
│        Layered                 │           Clean Architecture               │
├────────────────────────────────┼────────────────────────────────────────────┤
│ UI → Business → Data Access    │ UI → Application → Domain                  │
│                                │           ↑                                │
│                                │ Infrastructure                             │
├────────────────────────────────┼────────────────────────────────────────────┤
│ Business layer depends on      │ Domain is independent                      │
│ Data Access layer              │ Application defines interfaces             │
│                                │ Infrastructure implements them             │
├────────────────────────────────┼────────────────────────────────────────────┤
│ Database-centric               │ Domain-centric                             │
│ (design starts from database)  │ (design starts from domain)                │
├────────────────────────────────┼────────────────────────────────────────────┤
│ Harder to test business logic  │ Domain is highly testable                  │
│ without database               │ (no external dependencies)                 │
├────────────────────────────────┼────────────────────────────────────────────┤
│ Framework coupled              │ Framework independent                       │
│                                │ (easy to swap frameworks)                  │
└────────────────────────────────┴────────────────────────────────────────────┘
```

## 12.9 Câu hỏi ôn tập

1. The Dependency Rule là gì? Tại sao quan trọng?
2. Domain Layer không được phụ thuộc vào gì?
3. Ports và Adapters là gì trong Clean Architecture?
4. Tại sao Application Layer định nghĩa interfaces mà Infrastructure implements?
5. So sánh Entity trong Domain với Entity trong EF Core?

---
**Tiếp theo**: [Chương 13: Microservices Architecture](./03-microservices.md)
