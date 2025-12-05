# Chương 14: Event-Driven Architecture

## 14.1 Tổng quan

**Event-Driven Architecture (EDA)** là pattern kiến trúc trong đó các components communicate bằng cách producing và consuming events.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     EVENT-DRIVEN ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│    ┌────────────┐                                    ┌────────────┐         │
│    │  Producer  │──── Event ────▶┌─────────────┐────▶│ Consumer 1 │         │
│    │  (Source)  │                │   Event     │────▶│ Consumer 2 │         │
│    └────────────┘                │   Broker    │────▶│ Consumer 3 │         │
│                                  │             │     └────────────┘         │
│    ┌────────────┐                │ (RabbitMQ   │                            │
│    │  Producer  │──── Event ────▶│  Kafka,     │     ┌────────────┐         │
│    │  (Source)  │                │  Azure SB)  │────▶│ Consumer 4 │         │
│    └────────────┘                └─────────────┘     └────────────┘         │
│                                                                             │
│    Key Concepts:                                                            │
│    - Events are immutable facts                                             │
│    - Producers don't know about consumers                                   │
│    - Loose coupling between components                                      │
│    - Asynchronous communication                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 14.2 Event Types

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EVENT TYPES                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   1. DOMAIN EVENTS (Business Events)                                        │
│      ├── Represent something that happened in the domain                    │
│      ├── Named in past tense (OrderCreated, PaymentReceived)                │
│      └── Examples:                                                          │
│          - OrderPlacedEvent                                                 │
│          - CustomerRegisteredEvent                                          │
│          - InventoryDepletedEvent                                           │
│                                                                             │
│   2. INTEGRATION EVENTS (Cross-Service Events)                              │
│      ├── Events published to other services/systems                         │
│      ├── May be simplified version of domain events                         │
│      └── Examples:                                                          │
│          - OrderCreatedIntegrationEvent                                     │
│          - PaymentProcessedIntegrationEvent                                 │
│                                                                             │
│   3. NOTIFICATION EVENTS (Fire and Forget)                                  │
│      ├── Notify that something happened                                     │
│      ├── Contains minimal data (just ID/reference)                          │
│      └── Consumer fetches full data if needed                               │
│                                                                             │
│   4. EVENT-CARRIED STATE TRANSFER                                           │
│      ├── Contains full state/data                                           │
│      ├── Reduces need for callbacks                                         │
│      └── Larger payload, but more self-contained                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 14.3 Implementation trong .NET

### Domain Events (In-Process)

```csharp
// Base event
public abstract record DomainEvent
{
    public Guid Id { get; } = Guid.NewGuid();
    public DateTime OccurredOn { get; } = DateTime.UtcNow;
}

// Specific events
public record OrderCreatedEvent(
    Guid OrderId,
    Guid CustomerId,
    List<OrderItemInfo> Items,
    decimal TotalAmount
) : DomainEvent;

public record OrderItemInfo(Guid ProductId, int Quantity, decimal UnitPrice);

public record OrderShippedEvent(
    Guid OrderId,
    string TrackingNumber,
    DateTime ShippedAt
) : DomainEvent;

// Entity with domain events
public abstract class Entity
{
    private readonly List<DomainEvent> _domainEvents = new();
    public IReadOnlyCollection<DomainEvent> DomainEvents => _domainEvents.AsReadOnly();
    
    protected void AddDomainEvent(DomainEvent eventItem)
    {
        _domainEvents.Add(eventItem);
    }
    
    public void ClearDomainEvents()
    {
        _domainEvents.Clear();
    }
}

public class Order : Entity
{
    public Guid Id { get; private set; }
    public Guid CustomerId { get; private set; }
    
    public static Order Create(Guid customerId, List<OrderItem> items)
    {
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = customerId
        };
        
        var @event = new OrderCreatedEvent(
            order.Id,
            customerId,
            items.Select(i => new OrderItemInfo(i.ProductId, i.Quantity, i.UnitPrice)).ToList(),
            items.Sum(i => i.Quantity * i.UnitPrice)
        );
        
        order.AddDomainEvent(@event);
        return order;
    }
    
    public void Ship(string trackingNumber)
    {
        Status = OrderStatus.Shipped;
        ShippedAt = DateTime.UtcNow;
        
        AddDomainEvent(new OrderShippedEvent(Id, trackingNumber, ShippedAt.Value));
    }
}
```

### Event Dispatcher using MediatR

```csharp
// Event handler interface (using MediatR)
public interface IDomainEventHandler<TEvent> : INotificationHandler<TEvent>
    where TEvent : DomainEvent
{
}

// Event handlers
public class OrderCreatedEventHandler : IDomainEventHandler<OrderCreatedEvent>
{
    private readonly IEmailService _emailService;
    private readonly IInventoryService _inventoryService;
    private readonly ILogger<OrderCreatedEventHandler> _logger;
    
    public OrderCreatedEventHandler(
        IEmailService emailService,
        IInventoryService inventoryService,
        ILogger<OrderCreatedEventHandler> logger)
    {
        _emailService = emailService;
        _inventoryService = inventoryService;
        _logger = logger;
    }
    
    public async Task Handle(OrderCreatedEvent notification, CancellationToken cancellationToken)
    {
        _logger.LogInformation("Handling OrderCreatedEvent for order {OrderId}", notification.OrderId);
        
        // Reserve inventory
        await _inventoryService.ReserveItemsAsync(
            notification.Items.Select(i => (i.ProductId, i.Quantity)).ToList(),
            cancellationToken);
        
        // Send confirmation email
        await _emailService.SendOrderConfirmationAsync(
            notification.OrderId,
            notification.CustomerId,
            cancellationToken);
    }
}

public class AnalyticsEventHandler : IDomainEventHandler<OrderCreatedEvent>
{
    private readonly IAnalyticsService _analyticsService;
    
    public AnalyticsEventHandler(IAnalyticsService analyticsService)
    {
        _analyticsService = analyticsService;
    }
    
    public async Task Handle(OrderCreatedEvent notification, CancellationToken cancellationToken)
    {
        await _analyticsService.TrackOrderAsync(notification);
    }
}

// Dispatch events after saving
public class DomainEventDispatcher
{
    private readonly IMediator _mediator;
    
    public DomainEventDispatcher(IMediator mediator)
    {
        _mediator = mediator;
    }
    
    public async Task DispatchEventsAsync(IEnumerable<Entity> entities)
    {
        var domainEvents = entities
            .SelectMany(e => e.DomainEvents)
            .ToList();
            
        foreach (var entity in entities)
        {
            entity.ClearDomainEvents();
        }
        
        foreach (var domainEvent in domainEvents)
        {
            await _mediator.Publish(domainEvent);
        }
    }
}

// DbContext with event dispatching
public class AppDbContext : DbContext
{
    private readonly IMediator _mediator;
    
    public AppDbContext(DbContextOptions options, IMediator mediator) : base(options)
    {
        _mediator = mediator;
    }
    
    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        // Get entities with domain events
        var entitiesWithEvents = ChangeTracker
            .Entries<Entity>()
            .Where(e => e.Entity.DomainEvents.Any())
            .Select(e => e.Entity)
            .ToList();
        
        // Save changes first
        var result = await base.SaveChangesAsync(cancellationToken);
        
        // Then dispatch events
        var dispatcher = new DomainEventDispatcher(_mediator);
        await dispatcher.DispatchEventsAsync(entitiesWithEvents);
        
        return result;
    }
}
```

### Integration Events (Cross-Service)

```csharp
// Integration event base
public abstract record IntegrationEvent
{
    public Guid Id { get; } = Guid.NewGuid();
    public DateTime CreatedAt { get; } = DateTime.UtcNow;
}

public record OrderCreatedIntegrationEvent(
    Guid OrderId,
    Guid CustomerId,
    decimal TotalAmount,
    string CustomerEmail
) : IntegrationEvent;

// Event bus interface
public interface IEventBus
{
    Task PublishAsync<TEvent>(TEvent @event, CancellationToken cancellationToken = default)
        where TEvent : IntegrationEvent;
        
    void Subscribe<TEvent, THandler>()
        where TEvent : IntegrationEvent
        where THandler : IIntegrationEventHandler<TEvent>;
}

public interface IIntegrationEventHandler<TEvent>
    where TEvent : IntegrationEvent
{
    Task HandleAsync(TEvent @event, CancellationToken cancellationToken = default);
}

// RabbitMQ Implementation
public class RabbitMQEventBus : IEventBus, IDisposable
{
    private readonly IConnection _connection;
    private readonly IModel _channel;
    private readonly IServiceProvider _serviceProvider;
    private readonly string _exchangeName;
    private readonly Dictionary<string, Type> _handlers = new();
    
    public RabbitMQEventBus(
        RabbitMQSettings settings,
        IServiceProvider serviceProvider)
    {
        _serviceProvider = serviceProvider;
        _exchangeName = settings.ExchangeName;
        
        var factory = new ConnectionFactory
        {
            HostName = settings.HostName,
            UserName = settings.UserName,
            Password = settings.Password,
            DispatchConsumersAsync = true
        };
        
        _connection = factory.CreateConnection();
        _channel = _connection.CreateModel();
        _channel.ExchangeDeclare(_exchangeName, ExchangeType.Topic, durable: true);
    }
    
    public async Task PublishAsync<TEvent>(TEvent @event, CancellationToken cancellationToken = default)
        where TEvent : IntegrationEvent
    {
        var eventName = @event.GetType().Name;
        var message = JsonSerializer.Serialize(@event);
        var body = Encoding.UTF8.GetBytes(message);
        
        var properties = _channel.CreateBasicProperties();
        properties.DeliveryMode = 2; // Persistent
        properties.ContentType = "application/json";
        properties.MessageId = @event.Id.ToString();
        
        _channel.BasicPublish(
            exchange: _exchangeName,
            routingKey: eventName,
            basicProperties: properties,
            body: body);
            
        await Task.CompletedTask;
    }
    
    public void Subscribe<TEvent, THandler>()
        where TEvent : IntegrationEvent
        where THandler : IIntegrationEventHandler<TEvent>
    {
        var eventName = typeof(TEvent).Name;
        var handlerType = typeof(THandler);
        
        _handlers[eventName] = handlerType;
        
        // Create queue for this handler
        var queueName = $"{eventName}_{handlerType.Name}";
        _channel.QueueDeclare(queueName, durable: true, exclusive: false, autoDelete: false);
        _channel.QueueBind(queueName, _exchangeName, eventName);
        
        var consumer = new AsyncEventingBasicConsumer(_channel);
        consumer.Received += async (sender, args) =>
        {
            var message = Encoding.UTF8.GetString(args.Body.ToArray());
            var @event = JsonSerializer.Deserialize<TEvent>(message);
            
            using var scope = _serviceProvider.CreateScope();
            var handler = scope.ServiceProvider.GetRequiredService<THandler>();
            
            try
            {
                await handler.HandleAsync(@event);
                _channel.BasicAck(args.DeliveryTag, multiple: false);
            }
            catch (Exception)
            {
                _channel.BasicNack(args.DeliveryTag, multiple: false, requeue: true);
                throw;
            }
        };
        
        _channel.BasicConsume(queueName, autoAck: false, consumer);
    }
    
    public void Dispose()
    {
        _channel?.Dispose();
        _connection?.Dispose();
    }
}

// Usage in Order Service
public class OrderService
{
    private readonly IOrderRepository _repository;
    private readonly IEventBus _eventBus;
    
    public async Task<Order> CreateOrderAsync(CreateOrderCommand command)
    {
        var order = Order.Create(command.CustomerId, command.Items);
        
        await _repository.AddAsync(order);
        
        // Publish integration event for other services
        await _eventBus.PublishAsync(new OrderCreatedIntegrationEvent(
            order.Id,
            order.CustomerId,
            order.TotalAmount,
            command.CustomerEmail));
        
        return order;
    }
}

// Handler in Notification Service
public class SendOrderConfirmationHandler : IIntegrationEventHandler<OrderCreatedIntegrationEvent>
{
    private readonly IEmailService _emailService;
    
    public async Task HandleAsync(OrderCreatedIntegrationEvent @event, CancellationToken cancellationToken)
    {
        await _emailService.SendAsync(
            @event.CustomerEmail,
            "Order Confirmation",
            $"Thank you for your order #{@event.OrderId}. Total: {@event.TotalAmount:C}");
    }
}
```

## 14.4 Event Sourcing

```csharp
// Event Store
public interface IEventStore
{
    Task<IEnumerable<EventDescriptor>> GetEventsAsync(Guid aggregateId);
    Task SaveEventsAsync(Guid aggregateId, IEnumerable<DomainEvent> events, int expectedVersion);
}

public class EventDescriptor
{
    public Guid Id { get; set; }
    public Guid AggregateId { get; set; }
    public string EventType { get; set; }
    public string EventData { get; set; }
    public int Version { get; set; }
    public DateTime Timestamp { get; set; }
}

public class SqlEventStore : IEventStore
{
    private readonly AppDbContext _context;
    private readonly IEventBus _eventBus;
    
    public async Task<IEnumerable<EventDescriptor>> GetEventsAsync(Guid aggregateId)
    {
        return await _context.Events
            .Where(e => e.AggregateId == aggregateId)
            .OrderBy(e => e.Version)
            .ToListAsync();
    }
    
    public async Task SaveEventsAsync(Guid aggregateId, IEnumerable<DomainEvent> events, int expectedVersion)
    {
        var currentVersion = await _context.Events
            .Where(e => e.AggregateId == aggregateId)
            .MaxAsync(e => (int?)e.Version) ?? 0;
            
        if (currentVersion != expectedVersion)
            throw new ConcurrencyException($"Expected version {expectedVersion}, but was {currentVersion}");
        
        var version = expectedVersion;
        foreach (var @event in events)
        {
            version++;
            
            var descriptor = new EventDescriptor
            {
                Id = Guid.NewGuid(),
                AggregateId = aggregateId,
                EventType = @event.GetType().AssemblyQualifiedName,
                EventData = JsonSerializer.Serialize(@event, @event.GetType()),
                Version = version,
                Timestamp = DateTime.UtcNow
            };
            
            await _context.Events.AddAsync(descriptor);
            
            // Publish to event bus for projections
            await _eventBus.PublishAsync(@event);
        }
        
        await _context.SaveChangesAsync();
    }
}

// Aggregate with Event Sourcing
public abstract class EventSourcedAggregate
{
    private readonly List<DomainEvent> _changes = new();
    
    public Guid Id { get; protected set; }
    public int Version { get; private set; } = -1;
    
    public IReadOnlyList<DomainEvent> GetUncommittedChanges() => _changes.AsReadOnly();
    
    public void MarkChangesAsCommitted()
    {
        Version += _changes.Count;
        _changes.Clear();
    }
    
    public void LoadFromHistory(IEnumerable<DomainEvent> history)
    {
        foreach (var @event in history)
        {
            Apply(@event);
            Version++;
        }
    }
    
    protected void ApplyChange(DomainEvent @event)
    {
        Apply(@event);
        _changes.Add(@event);
    }
    
    protected abstract void Apply(DomainEvent @event);
}

// Order as Event-Sourced Aggregate
public class Order : EventSourcedAggregate
{
    public Guid CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public List<OrderItem> Items { get; private set; } = new();
    public Money TotalAmount { get; private set; }
    
    // Commands create events
    public static Order Create(Guid customerId)
    {
        var order = new Order();
        order.ApplyChange(new OrderCreatedEvent(Guid.NewGuid(), customerId));
        return order;
    }
    
    public void AddItem(Guid productId, int quantity, decimal price)
    {
        if (Status != OrderStatus.Draft)
            throw new DomainException("Cannot modify non-draft order");
            
        ApplyChange(new OrderItemAddedEvent(Id, productId, quantity, price));
    }
    
    public void Submit()
    {
        if (!Items.Any())
            throw new DomainException("Cannot submit empty order");
            
        ApplyChange(new OrderSubmittedEvent(Id));
    }
    
    // Apply events to rebuild state
    protected override void Apply(DomainEvent @event)
    {
        switch (@event)
        {
            case OrderCreatedEvent e:
                Id = e.OrderId;
                CustomerId = e.CustomerId;
                Status = OrderStatus.Draft;
                TotalAmount = Money.Zero("USD");
                break;
                
            case OrderItemAddedEvent e:
                Items.Add(new OrderItem(e.ProductId, e.Quantity, e.Price));
                TotalAmount = new Money(Items.Sum(i => i.Quantity * i.Price), "USD");
                break;
                
            case OrderSubmittedEvent:
                Status = OrderStatus.Submitted;
                break;
        }
    }
}

// Repository using Event Store
public class EventSourcedOrderRepository : IOrderRepository
{
    private readonly IEventStore _eventStore;
    
    public async Task<Order> GetByIdAsync(Guid id)
    {
        var events = await _eventStore.GetEventsAsync(id);
        
        if (!events.Any())
            return null;
            
        var order = new Order();
        var domainEvents = events.Select(DeserializeEvent);
        order.LoadFromHistory(domainEvents);
        
        return order;
    }
    
    public async Task SaveAsync(Order order)
    {
        var changes = order.GetUncommittedChanges();
        
        await _eventStore.SaveEventsAsync(order.Id, changes, order.Version);
        
        order.MarkChangesAsCommitted();
    }
    
    private DomainEvent DeserializeEvent(EventDescriptor descriptor)
    {
        var eventType = Type.GetType(descriptor.EventType);
        return (DomainEvent)JsonSerializer.Deserialize(descriptor.EventData, eventType);
    }
}
```

## 14.5 CQRS (Command Query Responsibility Segregation)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CQRS Pattern                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                            ┌─────────────┐                                  │
│                            │   Client    │                                  │
│                            └──────┬──────┘                                  │
│                                   │                                         │
│                    ┌──────────────┴──────────────┐                          │
│                    │                             │                          │
│              Commands                         Queries                       │
│                    │                             │                          │
│                    ▼                             ▼                          │
│           ┌───────────────┐             ┌───────────────┐                   │
│           │   Command     │             │    Query      │                   │
│           │   Handler     │             │    Handler    │                   │
│           └───────┬───────┘             └───────┬───────┘                   │
│                   │                             │                           │
│                   ▼                             ▼                           │
│           ┌───────────────┐             ┌───────────────┐                   │
│           │  Write Model  │────Event───▶│  Read Model   │                   │
│           │  (Domain)     │  Projection │  (Optimized)  │                   │
│           └───────┬───────┘             └───────┬───────┘                   │
│                   │                             │                           │
│                   ▼                             ▼                           │
│           ┌───────────────┐             ┌───────────────┐                   │
│           │  Event Store  │             │   Read DB     │                   │
│           │  / Write DB   │             │  (Denormalized│                   │
│           └───────────────┘             │   for reads)  │                   │
│                                         └───────────────┘                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

```csharp
// Command
public record CreateOrderCommand(
    Guid CustomerId,
    List<OrderItemDto> Items
) : IRequest<Guid>;

public class CreateOrderCommandHandler : IRequestHandler<CreateOrderCommand, Guid>
{
    private readonly IOrderRepository _repository;
    
    public async Task<Guid> Handle(CreateOrderCommand request, CancellationToken cancellationToken)
    {
        var order = Order.Create(request.CustomerId);
        
        foreach (var item in request.Items)
        {
            order.AddItem(item.ProductId, item.Quantity, item.Price);
        }
        
        order.Submit();
        
        await _repository.SaveAsync(order);
        
        return order.Id;
    }
}

// Query
public record GetOrderQuery(Guid OrderId) : IRequest<OrderReadModel>;

public class GetOrderQueryHandler : IRequestHandler<GetOrderQuery, OrderReadModel>
{
    private readonly IOrderReadRepository _readRepository;
    
    public async Task<OrderReadModel> Handle(GetOrderQuery request, CancellationToken cancellationToken)
    {
        return await _readRepository.GetByIdAsync(request.OrderId);
    }
}

// Read Model (Denormalized for fast queries)
public class OrderReadModel
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public string CustomerName { get; set; }  // Denormalized
    public string CustomerEmail { get; set; } // Denormalized
    public string Status { get; set; }
    public decimal TotalAmount { get; set; }
    public DateTime CreatedAt { get; set; }
    public List<OrderItemReadModel> Items { get; set; }
}

public class OrderItemReadModel
{
    public Guid ProductId { get; set; }
    public string ProductName { get; set; }  // Denormalized
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }
    public decimal Subtotal { get; set; }
}

// Projection - Updates read model from events
public class OrderProjection : IEventHandler<OrderCreatedEvent>, 
                               IEventHandler<OrderItemAddedEvent>,
                               IEventHandler<OrderSubmittedEvent>
{
    private readonly OrderReadDbContext _readDb;
    private readonly ICustomerService _customerService;
    private readonly IProductService _productService;
    
    public async Task HandleAsync(OrderCreatedEvent @event)
    {
        var customer = await _customerService.GetByIdAsync(@event.CustomerId);
        
        var readModel = new OrderReadModel
        {
            Id = @event.OrderId,
            CustomerId = @event.CustomerId,
            CustomerName = customer.Name,
            CustomerEmail = customer.Email,
            Status = "Draft",
            TotalAmount = 0,
            CreatedAt = @event.OccurredOn,
            Items = new List<OrderItemReadModel>()
        };
        
        await _readDb.Orders.AddAsync(readModel);
        await _readDb.SaveChangesAsync();
    }
    
    public async Task HandleAsync(OrderItemAddedEvent @event)
    {
        var order = await _readDb.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == @event.OrderId);
            
        var product = await _productService.GetByIdAsync(@event.ProductId);
        
        order.Items.Add(new OrderItemReadModel
        {
            ProductId = @event.ProductId,
            ProductName = product.Name,
            Quantity = @event.Quantity,
            UnitPrice = @event.Price,
            Subtotal = @event.Quantity * @event.Price
        });
        
        order.TotalAmount = order.Items.Sum(i => i.Subtotal);
        
        await _readDb.SaveChangesAsync();
    }
    
    public async Task HandleAsync(OrderSubmittedEvent @event)
    {
        var order = await _readDb.Orders.FindAsync(@event.OrderId);
        order.Status = "Submitted";
        await _readDb.SaveChangesAsync();
    }
}
```

## 14.6 Patterns Summary

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     EVENT-DRIVEN PATTERNS                                    │
├──────────────────────┬──────────────────────────────────────────────────────┤
│ Pattern              │ Description                                          │
├──────────────────────┼──────────────────────────────────────────────────────┤
│ Event Notification   │ Notify that something happened                       │
│                      │ Consumer fetches data if needed                      │
├──────────────────────┼──────────────────────────────────────────────────────┤
│ Event-Carried State  │ Event contains all needed data                       │
│ Transfer             │ Consumer doesn't need callbacks                      │
├──────────────────────┼──────────────────────────────────────────────────────┤
│ Event Sourcing       │ Store events as source of truth                      │
│                      │ Rebuild state from event history                     │
├──────────────────────┼──────────────────────────────────────────────────────┤
│ CQRS                 │ Separate read and write models                       │
│                      │ Different optimization strategies                    │
├──────────────────────┼──────────────────────────────────────────────────────┤
│ Saga                 │ Coordinate distributed transactions                  │
│                      │ Use compensating transactions                        │
├──────────────────────┼──────────────────────────────────────────────────────┤
│ Outbox Pattern       │ Reliable event publishing                            │
│                      │ Atomicity between DB and events                      │
└──────────────────────┴──────────────────────────────────────────────────────┘
```

## 14.7 Outbox Pattern

```csharp
// Ensure events are published reliably
public class OutboxMessage
{
    public Guid Id { get; set; }
    public string EventType { get; set; }
    public string Payload { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? ProcessedAt { get; set; }
}

public class OrderService
{
    private readonly AppDbContext _context;
    
    public async Task CreateOrderAsync(CreateOrderCommand command)
    {
        using var transaction = await _context.Database.BeginTransactionAsync();
        
        try
        {
            // Create order
            var order = Order.Create(command.CustomerId);
            await _context.Orders.AddAsync(order);
            
            // Add to outbox (same transaction)
            var outboxMessage = new OutboxMessage
            {
                Id = Guid.NewGuid(),
                EventType = nameof(OrderCreatedEvent),
                Payload = JsonSerializer.Serialize(new OrderCreatedEvent(order.Id, order.CustomerId)),
                CreatedAt = DateTime.UtcNow
            };
            await _context.OutboxMessages.AddAsync(outboxMessage);
            
            await _context.SaveChangesAsync();
            await transaction.CommitAsync();
        }
        catch
        {
            await transaction.RollbackAsync();
            throw;
        }
    }
}

// Background worker to process outbox
public class OutboxProcessor : BackgroundService
{
    private readonly IServiceProvider _serviceProvider;
    private readonly IEventBus _eventBus;
    
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            using var scope = _serviceProvider.CreateScope();
            var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
            
            var messages = await context.OutboxMessages
                .Where(m => m.ProcessedAt == null)
                .OrderBy(m => m.CreatedAt)
                .Take(100)
                .ToListAsync(stoppingToken);
            
            foreach (var message in messages)
            {
                try
                {
                    var eventType = Type.GetType(message.EventType);
                    var @event = JsonSerializer.Deserialize(message.Payload, eventType);
                    
                    await _eventBus.PublishAsync((IntegrationEvent)@event);
                    
                    message.ProcessedAt = DateTime.UtcNow;
                    await context.SaveChangesAsync(stoppingToken);
                }
                catch (Exception ex)
                {
                    // Log and retry later
                }
            }
            
            await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
        }
    }
}
```

## 14.8 Câu hỏi ôn tập

1. Domain Event và Integration Event khác nhau như thế nào?
2. Event Sourcing có ưu điểm và nhược điểm gì?
3. CQRS giải quyết vấn đề gì? Khi nào nên dùng?
4. Outbox Pattern đảm bảo điều gì?
5. Làm thế nào để handle eventual consistency?

---

## 🎓 Tổng kết khóa học

Bạn đã hoàn thành tài liệu học tập về **Software Architecture and Design**! Hãy tiếp tục thực hành với các dự án thực tế để củng cố kiến thức.

### Lộ trình học tiếp theo:
1. **Thực hành**: Xây dựng một dự án nhỏ áp dụng các patterns đã học
2. **Deep dive**: Đọc sách gốc (GoF Design Patterns, Clean Architecture)
3. **Advanced topics**: DDD, Event Sourcing, Distributed Systems
4. **Certification**: Microsoft Certified: Azure Solutions Architect

---
*Chúc bạn học tập và áp dụng thành công!*
