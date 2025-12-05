# Chương 13: Microservices Architecture

## 13.1 Tổng quan

**Microservices Architecture** là style kiến trúc tổ chức ứng dụng thành collection of loosely coupled, independently deployable services.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     MONOLITH vs MICROSERVICES                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   MONOLITH:                          MICROSERVICES:                         │
│   ┌─────────────────────┐            ┌───────┐ ┌───────┐ ┌───────┐          │
│   │                     │            │ User  │ │ Order │ │Product│          │
│   │   Single Codebase   │            │Service│ │Service│ │Service│          │
│   │   Single Database   │            └───┬───┘ └───┬───┘ └───┬───┘          │
│   │   Single Deploy     │                │         │         │              │
│   │                     │            ┌───┴───┐ ┌───┴───┐ ┌───┴───┐          │
│   │  All Modules in     │            │  DB   │ │  DB   │ │  DB   │          │
│   │  Same Process       │            └───────┘ └───────┘ └───────┘          │
│   │                     │                                                   │
│   └─────────────────────┘            Each service: own codebase,            │
│                                      own database, own deployment           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 13.2 Key Characteristics

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   MICROSERVICES CHARACTERISTICS                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. Single Responsibility                                                  │
│      Mỗi service làm một việc và làm tốt                                    │
│                                                                             │
│   2. Independently Deployable                                               │
│      Deploy một service không ảnh hưởng services khác                       │
│                                                                             │
│   3. Decentralized Data Management                                          │
│      Mỗi service có database riêng                                          │
│                                                                             │
│   4. API-based Communication                                                │
│      Services communicate qua well-defined APIs                             │
│                                                                             │
│   5. Technology Diversity                                                   │
│      Có thể dùng tech stack khác nhau cho mỗi service                       │
│                                                                             │
│   6. Organized Around Business Capabilities                                 │
│      Services map với business domains                                      │
│                                                                             │
│   7. Resilience                                                             │
│      Failure của một service không crash toàn hệ thống                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 13.3 Microservices Architecture Diagram

```
                                    ┌─────────────────┐
                                    │   API Gateway   │
                                    │   (Kong/YARP)   │
                                    └────────┬────────┘
                                             │
              ┌──────────────────────────────┼──────────────────────────────┐
              │                              │                              │
              ▼                              ▼                              ▼
    ┌─────────────────┐            ┌─────────────────┐            ┌─────────────────┐
    │  User Service   │            │  Order Service  │            │Product Service  │
    │   (ASP.NET)     │            │   (ASP.NET)     │            │  (Node.js)      │
    ├─────────────────┤            ├─────────────────┤            ├─────────────────┤
    │ - Authentication│            │ - Order CRUD    │            │ - Product CRUD  │
    │ - User Profile  │            │ - Order Status  │            │ - Inventory     │
    │ - Authorization │            │ - Payments      │            │ - Categories    │
    └────────┬────────┘            └────────┬────────┘            └────────┬────────┘
             │                              │                              │
             ▼                              ▼                              ▼
    ┌─────────────────┐            ┌─────────────────┐            ┌─────────────────┐
    │   PostgreSQL    │            │    MongoDB      │            │  Elasticsearch  │
    │   (Users)       │            │   (Orders)      │            │  (Products)     │
    └─────────────────┘            └─────────────────┘            └─────────────────┘

                              Message Broker (RabbitMQ/Kafka)
    ┌─────────────────────────────────────────────────────────────────────────────┐
    │                              Event Bus                                       │
    │                                                                             │
    │   OrderCreatedEvent ──────────► InventoryService, NotificationService       │
    │   UserRegisteredEvent ────────► EmailService, AnalyticsService              │
    │   PaymentProcessedEvent ──────► OrderService, NotificationService           │
    │                                                                             │
    └─────────────────────────────────────────────────────────────────────────────┘
```

## 13.4 Communication Patterns

### Synchronous (Request/Response)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SYNCHRONOUS COMMUNICATION                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   HTTP/REST:                                                                │
│   ┌────────────┐     GET /orders/123     ┌────────────┐                     │
│   │   Client   │ ────────────────────────│   Order    │                     │
│   │            │ ◄────────────────────── │  Service   │                     │
│   └────────────┘     { order data }      └────────────┘                     │
│                                                                             │
│   gRPC (Binary, faster):                                                    │
│   ┌────────────┐     Protobuf Request    ┌────────────┐                     │
│   │   Client   │ ────────────────────────│   Order    │                     │
│   │            │ ◄────────────────────── │  Service   │                     │
│   └────────────┘     Protobuf Response   └────────────┘                     │
│                                                                             │
│   Use when:                                                                 │
│   - Need immediate response                                                 │
│   - Simple request/response pattern                                         │
│   - Low latency requirements                                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Asynchronous (Event-Driven)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   ASYNCHRONOUS COMMUNICATION                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Message Queue (Point-to-Point):                                           │
│   ┌────────────┐     ┌─────────────┐     ┌────────────┐                     │
│   │  Producer  │────▶│    Queue    │────▶│  Consumer  │                     │
│   └────────────┘     └─────────────┘     └────────────┘                     │
│                      (RabbitMQ, SQS)                                        │
│                                                                             │
│   Pub/Sub (One-to-Many):                                                    │
│   ┌────────────┐     ┌─────────────┐     ┌────────────┐                     │
│   │ Publisher  │────▶│    Topic    │────▶│Subscriber 1│                     │
│   └────────────┘     │             │────▶│Subscriber 2│                     │
│                      └─────────────┘────▶│Subscriber 3│                     │
│                      (Kafka, SNS)        └────────────┘                     │
│                                                                             │
│   Use when:                                                                 │
│   - Fire and forget                                                         │
│   - Long-running operations                                                 │
│   - Need to decouple services                                               │
│   - Event-driven architecture                                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 13.5 Patterns for Microservices

### API Gateway Pattern

```csharp
// Using YARP (Yet Another Reverse Proxy) in .NET
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();

app.MapReverseProxy();

app.Run();

// appsettings.json
{
  "ReverseProxy": {
    "Routes": {
      "users-route": {
        "ClusterId": "users-cluster",
        "Match": { "Path": "/api/users/{**catch-all}" }
      },
      "orders-route": {
        "ClusterId": "orders-cluster",
        "Match": { "Path": "/api/orders/{**catch-all}" }
      },
      "products-route": {
        "ClusterId": "products-cluster",
        "Match": { "Path": "/api/products/{**catch-all}" }
      }
    },
    "Clusters": {
      "users-cluster": {
        "Destinations": {
          "users-service": { "Address": "http://users-service:5001" }
        }
      },
      "orders-cluster": {
        "Destinations": {
          "orders-service": { "Address": "http://orders-service:5002" }
        }
      },
      "products-cluster": {
        "Destinations": {
          "products-service": { "Address": "http://products-service:5003" }
        }
      }
    }
  }
}
```

### Service Discovery Pattern

```csharp
// Using Consul for service discovery
public class ConsulServiceDiscovery : IServiceDiscovery
{
    private readonly IConsulClient _consulClient;
    
    public ConsulServiceDiscovery(IConsulClient consulClient)
    {
        _consulClient = consulClient;
    }
    
    public async Task<Uri> GetServiceUri(string serviceName)
    {
        var services = await _consulClient.Health.Service(serviceName, tag: null, passingOnly: true);
        
        if (!services.Response.Any())
            throw new ServiceNotFoundException(serviceName);
        
        // Simple round-robin
        var service = services.Response[Random.Shared.Next(services.Response.Length)];
        
        return new Uri($"http://{service.Service.Address}:{service.Service.Port}");
    }
    
    public async Task RegisterService(ServiceRegistration registration)
    {
        var registration = new AgentServiceRegistration
        {
            ID = registration.ServiceId,
            Name = registration.ServiceName,
            Address = registration.Host,
            Port = registration.Port,
            Check = new AgentServiceCheck
            {
                HTTP = $"http://{registration.Host}:{registration.Port}/health",
                Interval = TimeSpan.FromSeconds(10),
                Timeout = TimeSpan.FromSeconds(5)
            }
        };
        
        await _consulClient.Agent.ServiceRegister(registration);
    }
}
```

### Circuit Breaker Pattern

```csharp
// Using Polly for resilience
public static class HttpClientExtensions
{
    public static IHttpClientBuilder AddResiliencePolicies(this IHttpClientBuilder builder)
    {
        // Retry policy
        var retryPolicy = Policy<HttpResponseMessage>
            .Handle<HttpRequestException>()
            .OrResult(r => !r.IsSuccessStatusCode)
            .WaitAndRetryAsync(3, retryAttempt => 
                TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)));
        
        // Circuit breaker
        var circuitBreakerPolicy = Policy<HttpResponseMessage>
            .Handle<HttpRequestException>()
            .OrResult(r => r.StatusCode == HttpStatusCode.ServiceUnavailable)
            .CircuitBreakerAsync(
                handledEventsAllowedBeforeBreaking: 5,
                durationOfBreak: TimeSpan.FromSeconds(30),
                onBreak: (exception, duration) =>
                {
                    Console.WriteLine($"Circuit breaker opened for {duration}");
                },
                onReset: () =>
                {
                    Console.WriteLine("Circuit breaker reset");
                });
        
        // Timeout policy
        var timeoutPolicy = Policy.TimeoutAsync<HttpResponseMessage>(
            TimeSpan.FromSeconds(10));
        
        // Combine policies
        var policyWrap = Policy.WrapAsync(retryPolicy, circuitBreakerPolicy, timeoutPolicy);
        
        return builder.AddPolicyHandler(policyWrap);
    }
}

// Usage in DI
services.AddHttpClient<IOrderServiceClient, OrderServiceClient>()
    .AddResiliencePolicies();
```

### Saga Pattern (Distributed Transactions)

```csharp
// Orchestration-based Saga
public class CreateOrderSaga
{
    private readonly IOrderRepository _orderRepository;
    private readonly IPaymentService _paymentService;
    private readonly IInventoryService _inventoryService;
    private readonly INotificationService _notificationService;
    
    public async Task<SagaResult> ExecuteAsync(CreateOrderCommand command)
    {
        var sagaLog = new SagaLog();
        Order order = null;
        
        try
        {
            // Step 1: Create order
            order = await _orderRepository.CreateAsync(command);
            sagaLog.AddStep("OrderCreated", order.Id);
            
            // Step 2: Reserve inventory
            var reservation = await _inventoryService.ReserveAsync(order.Items);
            if (!reservation.Success)
            {
                await CompensateAsync(sagaLog);
                return SagaResult.Failure("Inventory reservation failed");
            }
            sagaLog.AddStep("InventoryReserved", reservation.ReservationId);
            
            // Step 3: Process payment
            var payment = await _paymentService.ProcessAsync(order.TotalAmount);
            if (!payment.Success)
            {
                await CompensateAsync(sagaLog);
                return SagaResult.Failure("Payment failed");
            }
            sagaLog.AddStep("PaymentProcessed", payment.TransactionId);
            
            // Step 4: Confirm order
            await _orderRepository.ConfirmAsync(order.Id);
            sagaLog.AddStep("OrderConfirmed", order.Id);
            
            // Step 5: Send notification
            await _notificationService.SendOrderConfirmationAsync(order);
            
            return SagaResult.Success(order.Id);
        }
        catch (Exception ex)
        {
            await CompensateAsync(sagaLog);
            return SagaResult.Failure(ex.Message);
        }
    }
    
    private async Task CompensateAsync(SagaLog sagaLog)
    {
        // Reverse in opposite order
        foreach (var step in sagaLog.Steps.Reverse())
        {
            switch (step.Name)
            {
                case "PaymentProcessed":
                    await _paymentService.RefundAsync(step.Data);
                    break;
                case "InventoryReserved":
                    await _inventoryService.ReleaseReservationAsync(step.Data);
                    break;
                case "OrderCreated":
                    await _orderRepository.CancelAsync(step.Data);
                    break;
            }
        }
    }
}

// Event-driven Saga (Choreography)
public class OrderCreatedEventHandler : IEventHandler<OrderCreatedEvent>
{
    private readonly IInventoryService _inventoryService;
    private readonly IEventBus _eventBus;
    
    public async Task HandleAsync(OrderCreatedEvent @event)
    {
        var result = await _inventoryService.ReserveAsync(@event.OrderId, @event.Items);
        
        if (result.Success)
        {
            await _eventBus.PublishAsync(new InventoryReservedEvent(@event.OrderId, result.ReservationId));
        }
        else
        {
            await _eventBus.PublishAsync(new InventoryReservationFailedEvent(@event.OrderId, result.Error));
        }
    }
}
```

## 13.6 Data Management

### Database per Service

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DATABASE PER SERVICE                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐     │
│   │User Service │   │Order Service│   │Product Svc  │   │Search Svc   │     │
│   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘     │
│          │                 │                 │                 │            │
│          ▼                 ▼                 ▼                 ▼            │
│   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐     │
│   │ PostgreSQL  │   │   MongoDB   │   │  PostgreSQL │   │Elasticsearch│     │
│   │   (Users)   │   │  (Orders)   │   │ (Products)  │   │  (Search)   │     │
│   └─────────────┘   └─────────────┘   └─────────────┘   └─────────────┘     │
│                                                                             │
│   Benefits:                                                                 │
│   - Loose coupling                                                          │
│   - Technology choice per service                                           │
│   - Independent scaling                                                     │
│                                                                             │
│   Challenges:                                                               │
│   - Cross-service queries                                                   │
│   - Distributed transactions                                                │
│   - Data consistency                                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Event Sourcing

```csharp
// Event Sourcing for Order Service
public abstract record DomainEvent
{
    public Guid EventId { get; init; } = Guid.NewGuid();
    public DateTime Timestamp { get; init; } = DateTime.UtcNow;
    public int Version { get; init; }
}

public record OrderCreatedEvent(Guid OrderId, Guid CustomerId, Address ShippingAddress) : DomainEvent;
public record OrderItemAddedEvent(Guid OrderId, Guid ProductId, int Quantity, decimal Price) : DomainEvent;
public record OrderSubmittedEvent(Guid OrderId) : DomainEvent;
public record OrderPaidEvent(Guid OrderId, string TransactionId) : DomainEvent;
public record OrderShippedEvent(Guid OrderId, string TrackingNumber) : DomainEvent;

public class Order : AggregateRoot
{
    private readonly List<DomainEvent> _changes = new();
    
    public Guid CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public List<OrderItem> Items { get; private set; } = new();
    
    // Rebuild state from events
    public static Order FromEvents(IEnumerable<DomainEvent> events)
    {
        var order = new Order();
        foreach (var @event in events)
        {
            order.Apply(@event);
        }
        order._changes.Clear();
        return order;
    }
    
    // Apply events to update state
    private void Apply(DomainEvent @event)
    {
        switch (@event)
        {
            case OrderCreatedEvent e:
                Id = e.OrderId;
                CustomerId = e.CustomerId;
                Status = OrderStatus.Draft;
                break;
            case OrderItemAddedEvent e:
                Items.Add(new OrderItem(e.ProductId, e.Quantity, e.Price));
                break;
            case OrderSubmittedEvent:
                Status = OrderStatus.Submitted;
                break;
            case OrderPaidEvent:
                Status = OrderStatus.Paid;
                break;
            case OrderShippedEvent:
                Status = OrderStatus.Shipped;
                break;
        }
    }
    
    // Business methods that create events
    public static Order Create(Guid customerId, Address address)
    {
        var order = new Order();
        var @event = new OrderCreatedEvent(Guid.NewGuid(), customerId, address);
        order.Apply(@event);
        order._changes.Add(@event);
        return order;
    }
    
    public void AddItem(Guid productId, int quantity, decimal price)
    {
        var @event = new OrderItemAddedEvent(Id, productId, quantity, price);
        Apply(@event);
        _changes.Add(@event);
    }
    
    public void Submit()
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("Can only submit draft orders");
            
        var @event = new OrderSubmittedEvent(Id);
        Apply(@event);
        _changes.Add(@event);
    }
    
    public IReadOnlyList<DomainEvent> GetUncommittedChanges() => _changes.AsReadOnly();
    public void MarkChangesAsCommitted() => _changes.Clear();
}

// Event Store
public interface IEventStore
{
    Task<IEnumerable<DomainEvent>> GetEventsAsync(Guid aggregateId);
    Task SaveEventsAsync(Guid aggregateId, IEnumerable<DomainEvent> events, int expectedVersion);
}

public class SqlEventStore : IEventStore
{
    private readonly AppDbContext _context;
    
    public async Task<IEnumerable<DomainEvent>> GetEventsAsync(Guid aggregateId)
    {
        var events = await _context.EventStore
            .Where(e => e.AggregateId == aggregateId)
            .OrderBy(e => e.Version)
            .ToListAsync();
            
        return events.Select(e => JsonSerializer.Deserialize<DomainEvent>(e.Data));
    }
    
    public async Task SaveEventsAsync(Guid aggregateId, IEnumerable<DomainEvent> events, int expectedVersion)
    {
        foreach (var @event in events)
        {
            _context.EventStore.Add(new EventStoreEntry
            {
                EventId = @event.EventId,
                AggregateId = aggregateId,
                EventType = @event.GetType().Name,
                Data = JsonSerializer.Serialize(@event),
                Version = ++expectedVersion,
                Timestamp = @event.Timestamp
            });
        }
        
        await _context.SaveChangesAsync();
    }
}
```

## 13.7 Deployment và Containerization

```yaml
# docker-compose.yml
version: '3.8'

services:
  api-gateway:
    build: ./src/ApiGateway
    ports:
      - "5000:80"
    depends_on:
      - user-service
      - order-service
      - product-service
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      
  user-service:
    build: ./src/UserService
    ports:
      - "5001:80"
    depends_on:
      - user-db
      - rabbitmq
    environment:
      - ConnectionStrings__Default=Host=user-db;Database=users;Username=postgres;Password=secret
      - RabbitMQ__Host=rabbitmq
      
  order-service:
    build: ./src/OrderService
    ports:
      - "5002:80"
    depends_on:
      - order-db
      - rabbitmq
    environment:
      - ConnectionStrings__MongoDB=mongodb://order-db:27017/orders
      - RabbitMQ__Host=rabbitmq
      
  product-service:
    build: ./src/ProductService
    ports:
      - "5003:80"
    depends_on:
      - product-db
      - elasticsearch
    environment:
      - ConnectionStrings__Default=Host=product-db;Database=products;Username=postgres;Password=secret
      - Elasticsearch__Url=http://elasticsearch:9200
      
  user-db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=users
    volumes:
      - user-data:/var/lib/postgresql/data
      
  order-db:
    image: mongo:6
    volumes:
      - order-data:/data/db
      
  product-db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=products
    volumes:
      - product-data:/var/lib/postgresql/data
      
  elasticsearch:
    image: elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    volumes:
      - es-data:/usr/share/elasticsearch/data
      
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "15672:15672"
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq

volumes:
  user-data:
  order-data:
  product-data:
  es-data:
  rabbitmq-data:
```

## 13.8 Pros and Cons

### Advantages ✅

| Advantage | Description |
|-----------|-------------|
| Independent Deployment | Deploy từng service riêng biệt |
| Technology Diversity | Chọn tech stack phù hợp cho mỗi service |
| Scalability | Scale từng service theo nhu cầu |
| Fault Isolation | Lỗi một service không crash toàn hệ thống |
| Team Autonomy | Teams làm việc độc lập |
| Faster Development | Song song phát triển các services |

### Disadvantages ❌

| Disadvantage | Description |
|--------------|-------------|
| Complexity | Distributed systems khó quản lý |
| Network Latency | Communication overhead giữa services |
| Data Consistency | Khó đảm bảo consistency |
| Testing | Integration testing phức tạp |
| DevOps Overhead | Cần mature DevOps practices |
| Debugging | Tracing requests khó khăn |

## 13.9 Khi nào dùng Microservices?

```
✅ DÙNG MICROSERVICES KHI:
├── Team lớn (> 10 developers)
├── Ứng dụng phức tạp với nhiều domains
├── Cần scale độc lập các components
├── Cần technology diversity
├── Có mature DevOps practices
└── Cần deploy độc lập và thường xuyên

❌ KHÔNG DÙNG MICROSERVICES KHI:
├── Team nhỏ (< 5 developers)
├── Startup MVP/proof of concept
├── Ứng dụng đơn giản
├── Không có kinh nghiệm distributed systems
├── Không có DevOps infrastructure
└── Deadline gấp
```

## 13.10 Câu hỏi ôn tập

1. Microservices khác Monolith như thế nào?
2. API Gateway giải quyết vấn đề gì?
3. Saga pattern xử lý distributed transactions như thế nào?
4. Event Sourcing là gì? Khi nào dùng?
5. Thách thức lớn nhất của Microservices là gì?

---
**Tiếp theo**: [Chương 14: Event-Driven Architecture](./04-event-driven.md)
