# Chương 10: Behavioral Design Patterns

## 10.1 Tổng quan

**Behavioral Patterns** tập trung vào algorithms và sự phân chia responsibilities giữa các objects. Chúng mô tả không chỉ patterns của objects/classes mà còn patterns của communication giữa chúng.

```
┌─────────────────────────────────────────────────────────────────┐
│                   BEHAVIORAL PATTERNS (GoF)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────┐    Đóng gói request thành object          │
│   │    Command      │    để parameterize và queue operations    │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Tránh coupling sender với receiver     │
│   │ Chain of Resp.  │    bằng cách cho nhiều objects cơ hội     │
│   └─────────────────┘    xử lý request                          │
│                                                                 │
│   ┌─────────────────┐    Đóng gói family of algorithms          │
│   │    Strategy     │    làm cho chúng interchangeable          │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Định nghĩa one-to-many dependency      │
│   │    Observer     │    để notify tất cả dependents            │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Cho phép object thay đổi behavior      │
│   │     State       │    khi internal state thay đổi            │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Định nghĩa skeleton của algorithm      │
│   │Template Method  │    để subclass override specific steps    │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Trung gian điều phối interaction       │
│   │    Mediator     │    giữa các objects                       │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Cung cấp cách access elements          │
│   │    Iterator     │    của collection tuần tự                 │
│   └─────────────────┘                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10.2 Strategy Pattern

### Mục đích
Định nghĩa family of algorithms, đóng gói mỗi algorithm, và làm cho chúng interchangeable. Strategy cho phép algorithm thay đổi independently từ clients sử dụng nó.

### UML Diagram

```
┌────────────────────────┐
│        Context         │              ┌────────────────────────┐
├────────────────────────┤              │     <<interface>>      │
│ - strategy: IStrategy  │─────────────▶│       IStrategy        │
├────────────────────────┤              ├────────────────────────┤
│ + SetStrategy(s)       │              │ + Execute(): void      │
│ + ExecuteStrategy()    │              └───────────┬────────────┘
└────────────────────────┘                          △
                                                    │
                               ┌────────────────────┼────────────────────┐
                               │                    │                    │
                       ┌───────┴───────┐    ┌───────┴───────┐    ┌───────┴───────┐
                       │ ConcreteStratA│    │ ConcreteStratB│    │ ConcreteStratC│
                       ├───────────────┤    ├───────────────┤    ├───────────────┤
                       │ + Execute()   │    │ + Execute()   │    │ + Execute()   │
                       └───────────────┘    └───────────────┘    └───────────────┘
```

### Implementation trong C#

```csharp
// Strategy interface
public interface IPricingStrategy
{
    decimal CalculatePrice(Order order);
    string GetDescription();
}

// Concrete strategies
public class RegularPricing : IPricingStrategy
{
    public decimal CalculatePrice(Order order)
    {
        return order.Items.Sum(i => i.Price * i.Quantity);
    }
    
    public string GetDescription() => "Regular pricing";
}

public class HappyHourPricing : IPricingStrategy
{
    private readonly decimal _discountPercentage;
    
    public HappyHourPricing(decimal discountPercentage = 0.2m)
    {
        _discountPercentage = discountPercentage;
    }
    
    public decimal CalculatePrice(Order order)
    {
        var regularPrice = order.Items.Sum(i => i.Price * i.Quantity);
        return regularPrice * (1 - _discountPercentage);
    }
    
    public string GetDescription() => $"Happy Hour ({_discountPercentage:P0} off)";
}

public class VIPPricing : IPricingStrategy
{
    private readonly decimal _vipDiscount;
    private readonly decimal _freeShippingThreshold;
    
    public VIPPricing(decimal vipDiscount = 0.15m, decimal freeShippingThreshold = 50m)
    {
        _vipDiscount = vipDiscount;
        _freeShippingThreshold = freeShippingThreshold;
    }
    
    public decimal CalculatePrice(Order order)
    {
        var itemsTotal = order.Items.Sum(i => i.Price * i.Quantity);
        var discountedTotal = itemsTotal * (1 - _vipDiscount);
        
        // Free shipping for VIPs over threshold
        var shipping = discountedTotal >= _freeShippingThreshold ? 0 : order.ShippingCost;
        
        return discountedTotal + shipping;
    }
    
    public string GetDescription() => $"VIP ({_vipDiscount:P0} off + free shipping over ${_freeShippingThreshold})";
}

public class BulkOrderPricing : IPricingStrategy
{
    private readonly int _bulkThreshold;
    private readonly decimal _bulkDiscount;
    
    public BulkOrderPricing(int bulkThreshold = 10, decimal bulkDiscount = 0.25m)
    {
        _bulkThreshold = bulkThreshold;
        _bulkDiscount = bulkDiscount;
    }
    
    public decimal CalculatePrice(Order order)
    {
        var totalItems = order.Items.Sum(i => i.Quantity);
        var regularPrice = order.Items.Sum(i => i.Price * i.Quantity);
        
        if (totalItems >= _bulkThreshold)
        {
            return regularPrice * (1 - _bulkDiscount);
        }
        
        return regularPrice;
    }
    
    public string GetDescription() => $"Bulk ({_bulkDiscount:P0} off for {_bulkThreshold}+ items)";
}

// Context
public class ShoppingCart
{
    private IPricingStrategy _pricingStrategy;
    private readonly List<CartItem> _items = new();
    
    public ShoppingCart(IPricingStrategy pricingStrategy)
    {
        _pricingStrategy = pricingStrategy;
    }
    
    public void SetPricingStrategy(IPricingStrategy strategy)
    {
        _pricingStrategy = strategy;
    }
    
    public void AddItem(CartItem item)
    {
        _items.Add(item);
    }
    
    public decimal GetTotal()
    {
        var order = new Order { Items = _items, ShippingCost = 9.99m };
        return _pricingStrategy.CalculatePrice(order);
    }
    
    public void PrintReceipt()
    {
        Console.WriteLine("=== Shopping Cart ===");
        foreach (var item in _items)
        {
            Console.WriteLine($"{item.Name} x{item.Quantity} @ ${item.Price} = ${item.Price * item.Quantity}");
        }
        Console.WriteLine($"Pricing: {_pricingStrategy.GetDescription()}");
        Console.WriteLine($"Total: ${GetTotal():F2}");
    }
}

// Usage
var cart = new ShoppingCart(new RegularPricing());
cart.AddItem(new CartItem("Widget", 10.00m, 5));
cart.AddItem(new CartItem("Gadget", 25.00m, 2));

Console.WriteLine("Regular pricing:");
cart.PrintReceipt();
// Total: $100.00

Console.WriteLine("\nWith VIP pricing:");
cart.SetPricingStrategy(new VIPPricing());
cart.PrintReceipt();
// Total: $85.00 (15% off)

Console.WriteLine("\nDuring Happy Hour:");
cart.SetPricingStrategy(new HappyHourPricing(0.30m));
cart.PrintReceipt();
// Total: $70.00 (30% off)
```

---

## 10.3 Observer Pattern

### Mục đích
Định nghĩa one-to-many dependency giữa objects để khi một object thay đổi state, tất cả dependents được notified và updated tự động.

### UML Diagram

```
┌────────────────────────────┐          ┌────────────────────────┐
│        Subject             │          │     <<interface>>      │
├────────────────────────────┤          │       IObserver        │
│ - observers: List<IObserver>          ├────────────────────────┤
├────────────────────────────┤          │ + Update(data): void   │
│ + Attach(IObserver): void  │◀─────────└───────────┬────────────┘
│ + Detach(IObserver): void  │                      △
│ + Notify(): void           │                      │
└────────────────────────────┘         ┌────────────┴────────────┐
                                       │                         │
                               ┌───────┴────────┐      ┌─────────┴──────┐
                               │ ConcreteObsvrA │      │ ConcreteObsvrB │
                               ├────────────────┤      ├────────────────┤
                               │ + Update(data) │      │ + Update(data) │
                               └────────────────┘      └────────────────┘
```

### Implementation trong C#

```csharp
// Observer interface
public interface IStockObserver
{
    void Update(Stock stock);
}

// Subject
public class Stock
{
    private readonly List<IStockObserver> _observers = new();
    private decimal _price;
    
    public string Symbol { get; }
    
    public decimal Price
    {
        get => _price;
        set
        {
            if (_price != value)
            {
                var oldPrice = _price;
                _price = value;
                Notify(oldPrice);
            }
        }
    }
    
    public Stock(string symbol, decimal initialPrice)
    {
        Symbol = symbol;
        _price = initialPrice;
    }
    
    public void Attach(IStockObserver observer)
    {
        _observers.Add(observer);
    }
    
    public void Detach(IStockObserver observer)
    {
        _observers.Remove(observer);
    }
    
    private void Notify(decimal oldPrice)
    {
        foreach (var observer in _observers)
        {
            observer.Update(this);
        }
    }
}

// Concrete observers
public class StockDisplay : IStockObserver
{
    private readonly string _name;
    
    public StockDisplay(string name)
    {
        _name = name;
    }
    
    public void Update(Stock stock)
    {
        Console.WriteLine($"[{_name}] {stock.Symbol}: ${stock.Price:F2}");
    }
}

public class PriceAlertObserver : IStockObserver
{
    private readonly string _symbol;
    private readonly decimal _threshold;
    private readonly Action<Stock> _onThresholdReached;
    
    public PriceAlertObserver(string symbol, decimal threshold, Action<Stock> onThresholdReached)
    {
        _symbol = symbol;
        _threshold = threshold;
        _onThresholdReached = onThresholdReached;
    }
    
    public void Update(Stock stock)
    {
        if (stock.Symbol == _symbol && stock.Price >= _threshold)
        {
            _onThresholdReached(stock);
        }
    }
}

public class TradingBot : IStockObserver
{
    private readonly Dictionary<string, decimal> _lastPrices = new();
    
    public void Update(Stock stock)
    {
        if (_lastPrices.TryGetValue(stock.Symbol, out var lastPrice))
        {
            var change = (stock.Price - lastPrice) / lastPrice;
            
            if (change > 0.05m)
            {
                Console.WriteLine($"[TradingBot] {stock.Symbol} up {change:P2}! Consider SELL");
            }
            else if (change < -0.05m)
            {
                Console.WriteLine($"[TradingBot] {stock.Symbol} down {change:P2}! Consider BUY");
            }
        }
        
        _lastPrices[stock.Symbol] = stock.Price;
    }
}

// Usage
var appleStock = new Stock("AAPL", 150.00m);

// Create observers
var display1 = new StockDisplay("Main Display");
var display2 = new StockDisplay("Mobile App");
var tradingBot = new TradingBot();
var priceAlert = new PriceAlertObserver("AAPL", 160.00m, stock =>
{
    Console.WriteLine($"🚨 ALERT: {stock.Symbol} reached ${stock.Price}!");
});

// Attach observers
appleStock.Attach(display1);
appleStock.Attach(display2);
appleStock.Attach(tradingBot);
appleStock.Attach(priceAlert);

// Price changes - all observers notified
Console.WriteLine("=== Price Update 1 ===");
appleStock.Price = 155.00m;

Console.WriteLine("\n=== Price Update 2 ===");
appleStock.Price = 162.50m;

Console.WriteLine("\n=== Detaching Mobile App ===");
appleStock.Detach(display2);

Console.WriteLine("\n=== Price Update 3 ===");
appleStock.Price = 165.00m;
```

### .NET Built-in: IObservable<T> và IObserver<T>

```csharp
// Using .NET built-in interfaces
public class StockTicker : IObservable<StockPrice>
{
    private readonly List<IObserver<StockPrice>> _observers = new();
    
    public IDisposable Subscribe(IObserver<StockPrice> observer)
    {
        if (!_observers.Contains(observer))
            _observers.Add(observer);
            
        return new Unsubscriber(_observers, observer);
    }
    
    public void UpdatePrice(string symbol, decimal price)
    {
        var stockPrice = new StockPrice(symbol, price, DateTime.Now);
        
        foreach (var observer in _observers)
        {
            observer.OnNext(stockPrice);
        }
    }
    
    public void EndTransmission()
    {
        foreach (var observer in _observers)
        {
            observer.OnCompleted();
        }
        _observers.Clear();
    }
    
    private class Unsubscriber : IDisposable
    {
        private readonly List<IObserver<StockPrice>> _observers;
        private readonly IObserver<StockPrice> _observer;
        
        public Unsubscriber(List<IObserver<StockPrice>> observers, IObserver<StockPrice> observer)
        {
            _observers = observers;
            _observer = observer;
        }
        
        public void Dispose()
        {
            if (_observer != null && _observers.Contains(_observer))
                _observers.Remove(_observer);
        }
    }
}

public class StockReporter : IObserver<StockPrice>
{
    public void OnNext(StockPrice value)
    {
        Console.WriteLine($"{value.Symbol}: ${value.Price} at {value.Timestamp:HH:mm:ss}");
    }
    
    public void OnError(Exception error)
    {
        Console.WriteLine($"Error: {error.Message}");
    }
    
    public void OnCompleted()
    {
        Console.WriteLine("Trading session ended");
    }
}
```

---

## 10.4 Command Pattern

### Mục đích
Đóng gói request thành object, cho phép parameterize clients với different requests, queue hoặc log requests, và hỗ trợ undoable operations.

### UML Diagram

```
┌────────────────────────┐        ┌────────────────────────┐
│        Client          │        │        Invoker         │
└───────────┬────────────┘        ├────────────────────────┤
            │                     │ - command: ICommand    │
            │                     ├────────────────────────┤
            │                     │ + SetCommand(cmd)      │
            │                     │ + ExecuteCommand()     │
            │                     └───────────┬────────────┘
            │                                 │
            ▼                                 ▼
┌────────────────────────┐        ┌────────────────────────┐
│     <<interface>>      │        │       Receiver         │
│        ICommand        │        ├────────────────────────┤
├────────────────────────┤        │ + Action(): void       │
│ + Execute(): void      │◀───────│                        │
│ + Undo(): void         │        └────────────────────────┘
└───────────┬────────────┘
            △
            │
   ┌────────┴────────┐
   │ ConcreteCommand │
   ├─────────────────┤
   │ - receiver      │
   │ - state         │
   ├─────────────────┤
   │ + Execute()     │
   │ + Undo()        │
   └─────────────────┘
```

### Implementation trong C#

```csharp
// Command interface
public interface ICommand
{
    void Execute();
    void Undo();
    string GetDescription();
}

// Receiver
public class TextDocument
{
    private readonly StringBuilder _content = new();
    
    public string Content => _content.ToString();
    
    public void Insert(int position, string text)
    {
        _content.Insert(position, text);
        Console.WriteLine($"Inserted '{text}' at position {position}");
    }
    
    public void Delete(int position, int length)
    {
        var deleted = _content.ToString(position, length);
        _content.Remove(position, length);
        Console.WriteLine($"Deleted '{deleted}' from position {position}");
    }
    
    public void Replace(int position, int length, string newText)
    {
        Delete(position, length);
        Insert(position, newText);
    }
}

// Concrete commands
public class InsertTextCommand : ICommand
{
    private readonly TextDocument _document;
    private readonly int _position;
    private readonly string _text;
    
    public InsertTextCommand(TextDocument document, int position, string text)
    {
        _document = document;
        _position = position;
        _text = text;
    }
    
    public void Execute()
    {
        _document.Insert(_position, _text);
    }
    
    public void Undo()
    {
        _document.Delete(_position, _text.Length);
    }
    
    public string GetDescription() => $"Insert '{_text}' at {_position}";
}

public class DeleteTextCommand : ICommand
{
    private readonly TextDocument _document;
    private readonly int _position;
    private readonly int _length;
    private string _deletedText;
    
    public DeleteTextCommand(TextDocument document, int position, int length)
    {
        _document = document;
        _position = position;
        _length = length;
    }
    
    public void Execute()
    {
        _deletedText = _document.Content.Substring(_position, _length);
        _document.Delete(_position, _length);
    }
    
    public void Undo()
    {
        _document.Insert(_position, _deletedText);
    }
    
    public string GetDescription() => $"Delete {_length} chars at {_position}";
}

// Invoker with undo/redo support
public class TextEditor
{
    private readonly Stack<ICommand> _undoStack = new();
    private readonly Stack<ICommand> _redoStack = new();
    private readonly TextDocument _document;
    
    public TextEditor(TextDocument document)
    {
        _document = document;
    }
    
    public void ExecuteCommand(ICommand command)
    {
        command.Execute();
        _undoStack.Push(command);
        _redoStack.Clear(); // Clear redo stack on new command
    }
    
    public void Undo()
    {
        if (_undoStack.Count == 0)
        {
            Console.WriteLine("Nothing to undo");
            return;
        }
        
        var command = _undoStack.Pop();
        Console.WriteLine($"Undoing: {command.GetDescription()}");
        command.Undo();
        _redoStack.Push(command);
    }
    
    public void Redo()
    {
        if (_redoStack.Count == 0)
        {
            Console.WriteLine("Nothing to redo");
            return;
        }
        
        var command = _redoStack.Pop();
        Console.WriteLine($"Redoing: {command.GetDescription()}");
        command.Execute();
        _undoStack.Push(command);
    }
    
    public void ShowHistory()
    {
        Console.WriteLine("\n=== Command History ===");
        var commands = _undoStack.Reverse().ToList();
        for (int i = 0; i < commands.Count; i++)
        {
            Console.WriteLine($"{i + 1}. {commands[i].GetDescription()}");
        }
    }
}

// Usage
var document = new TextDocument();
var editor = new TextEditor(document);

// Execute commands
editor.ExecuteCommand(new InsertTextCommand(document, 0, "Hello"));
editor.ExecuteCommand(new InsertTextCommand(document, 5, " World"));
editor.ExecuteCommand(new InsertTextCommand(document, 11, "!"));

Console.WriteLine($"\nContent: {document.Content}");
editor.ShowHistory();

// Undo
Console.WriteLine("\n--- Undo operations ---");
editor.Undo();
Console.WriteLine($"Content: {document.Content}");

editor.Undo();
Console.WriteLine($"Content: {document.Content}");

// Redo
Console.WriteLine("\n--- Redo operations ---");
editor.Redo();
Console.WriteLine($"Content: {document.Content}");
```

### Command với Macro và Queue

```csharp
// Macro command - composite of commands
public class MacroCommand : ICommand
{
    private readonly List<ICommand> _commands = new();
    private readonly string _name;
    
    public MacroCommand(string name)
    {
        _name = name;
    }
    
    public void Add(ICommand command) => _commands.Add(command);
    
    public void Execute()
    {
        foreach (var command in _commands)
        {
            command.Execute();
        }
    }
    
    public void Undo()
    {
        // Undo in reverse order
        for (int i = _commands.Count - 1; i >= 0; i--)
        {
            _commands[i].Undo();
        }
    }
    
    public string GetDescription() => $"Macro: {_name} ({_commands.Count} commands)";
}

// Command queue for async execution
public class CommandQueue
{
    private readonly Queue<ICommand> _queue = new();
    private readonly CancellationTokenSource _cts = new();
    
    public void Enqueue(ICommand command)
    {
        _queue.Enqueue(command);
    }
    
    public async Task ProcessAsync()
    {
        while (!_cts.Token.IsCancellationRequested)
        {
            if (_queue.TryDequeue(out var command))
            {
                Console.WriteLine($"Processing: {command.GetDescription()}");
                command.Execute();
                await Task.Delay(100); // Simulate async work
            }
            else
            {
                await Task.Delay(50); // Wait for new commands
            }
        }
    }
    
    public void Stop() => _cts.Cancel();
}
```

---

## 10.5 Chain of Responsibility Pattern

### Mục đích
Tránh coupling sender của request với receiver bằng cách cho nhiều objects cơ hội xử lý request. Chain các receiving objects và pass request dọc theo chain cho đến khi một object xử lý nó.

### UML Diagram

```
┌────────────────────────────┐
│        <<abstract>>        │
│          Handler           │
├────────────────────────────┤
│ - nextHandler: Handler     │────┐
├────────────────────────────┤    │
│ + SetNext(Handler): Handler│    │
│ + Handle(request): void    │◀───┘
└───────────┬────────────────┘
            △
            │
   ┌────────┴────────┐────────────────┐
   │                 │                │
┌──┴──────────┐ ┌────┴─────────┐ ┌────┴─────────┐
│ HandlerA    │ │  HandlerB    │ │  HandlerC    │
├─────────────┤ ├──────────────┤ ├──────────────┤
│ + Handle()  │ │ + Handle()   │ │ + Handle()   │
└─────────────┘ └──────────────┘ └──────────────┘
```

### Implementation trong C#

```csharp
// Request
public class SupportTicket
{
    public string Id { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public TicketPriority Priority { get; set; }
    public TicketType Type { get; set; }
    public bool IsHandled { get; set; }
}

public enum TicketPriority { Low, Medium, High, Critical }
public enum TicketType { General, Technical, Billing, Security }

// Handler interface
public interface ISupportHandler
{
    ISupportHandler SetNext(ISupportHandler handler);
    void Handle(SupportTicket ticket);
}

// Base handler
public abstract class SupportHandler : ISupportHandler
{
    private ISupportHandler _nextHandler;
    
    public ISupportHandler SetNext(ISupportHandler handler)
    {
        _nextHandler = handler;
        return handler;
    }
    
    public virtual void Handle(SupportTicket ticket)
    {
        if (_nextHandler != null)
        {
            _nextHandler.Handle(ticket);
        }
        else if (!ticket.IsHandled)
        {
            Console.WriteLine($"[Unhandled] Ticket {ticket.Id}: No handler available");
        }
    }
    
    protected void MarkHandled(SupportTicket ticket, string handlerName)
    {
        ticket.IsHandled = true;
        Console.WriteLine($"[{handlerName}] Handled ticket {ticket.Id}: {ticket.Title}");
    }
}

// Concrete handlers
public class GeneralSupportHandler : SupportHandler
{
    public override void Handle(SupportTicket ticket)
    {
        if (ticket.Type == TicketType.General && ticket.Priority <= TicketPriority.Medium)
        {
            MarkHandled(ticket, "General Support");
            // Handle the ticket...
        }
        else
        {
            Console.WriteLine($"[General Support] Escalating ticket {ticket.Id}");
            base.Handle(ticket);
        }
    }
}

public class TechnicalSupportHandler : SupportHandler
{
    public override void Handle(SupportTicket ticket)
    {
        if (ticket.Type == TicketType.Technical)
        {
            MarkHandled(ticket, "Technical Support");
            // Handle technical issues...
        }
        else
        {
            base.Handle(ticket);
        }
    }
}

public class BillingSupportHandler : SupportHandler
{
    public override void Handle(SupportTicket ticket)
    {
        if (ticket.Type == TicketType.Billing)
        {
            MarkHandled(ticket, "Billing Support");
            // Handle billing issues...
        }
        else
        {
            base.Handle(ticket);
        }
    }
}

public class SecuritySupportHandler : SupportHandler
{
    public override void Handle(SupportTicket ticket)
    {
        if (ticket.Type == TicketType.Security || ticket.Priority == TicketPriority.Critical)
        {
            MarkHandled(ticket, "Security Team");
            // Handle security issues...
        }
        else
        {
            base.Handle(ticket);
        }
    }
}

public class ManagerHandler : SupportHandler
{
    public override void Handle(SupportTicket ticket)
    {
        if (ticket.Priority >= TicketPriority.High)
        {
            MarkHandled(ticket, "Manager");
            // Manager handles high priority...
        }
        else
        {
            base.Handle(ticket);
        }
    }
}

// Usage
// Build the chain
var general = new GeneralSupportHandler();
var technical = new TechnicalSupportHandler();
var billing = new BillingSupportHandler();
var security = new SecuritySupportHandler();
var manager = new ManagerHandler();

general
    .SetNext(technical)
    .SetNext(billing)
    .SetNext(security)
    .SetNext(manager);

// Test tickets
var tickets = new List<SupportTicket>
{
    new() { Id = "T001", Title = "How to reset password", Type = TicketType.General, Priority = TicketPriority.Low },
    new() { Id = "T002", Title = "App crashes on startup", Type = TicketType.Technical, Priority = TicketPriority.High },
    new() { Id = "T003", Title = "Wrong charge on invoice", Type = TicketType.Billing, Priority = TicketPriority.Medium },
    new() { Id = "T004", Title = "Suspicious login activity", Type = TicketType.Security, Priority = TicketPriority.Critical },
    new() { Id = "T005", Title = "VIP customer complaint", Type = TicketType.General, Priority = TicketPriority.Critical }
};

foreach (var ticket in tickets)
{
    Console.WriteLine($"\n--- Processing Ticket {ticket.Id} ---");
    general.Handle(ticket);
}
```

### Chain of Responsibility trong ASP.NET Core Middleware

```csharp
// ASP.NET Core middleware is a great example of Chain of Responsibility
public class LoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<LoggingMiddleware> _logger;
    
    public LoggingMiddleware(RequestDelegate next, ILogger<LoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }
    
    public async Task InvokeAsync(HttpContext context)
    {
        _logger.LogInformation($"Request: {context.Request.Method} {context.Request.Path}");
        
        await _next(context); // Pass to next handler in chain
        
        _logger.LogInformation($"Response: {context.Response.StatusCode}");
    }
}

// In Program.cs - building the middleware chain
app.UseMiddleware<LoggingMiddleware>();
app.UseAuthentication();
app.UseAuthorization();
app.UseEndpoints(...);
```

---

## 10.6 Template Method Pattern

### Mục đích
Định nghĩa skeleton của algorithm trong operation, deferring một số steps cho subclasses. Template Method cho phép subclasses redefine certain steps của algorithm mà không thay đổi algorithm's structure.

### UML Diagram

```
┌─────────────────────────────────────────┐
│           <<abstract>>                   │
│          AbstractClass                   │
├─────────────────────────────────────────┤
│                                         │
├─────────────────────────────────────────┤
│ + TemplateMethod(): void                │ ─── Defines algorithm skeleton
│   // Step1()                            │     Calls primitive operations
│   // Step2()                            │
│   // Step3()                            │
│ # abstract Step1(): void                │ ─── Primitive operations
│ # abstract Step2(): void                │     (must be implemented)
│ # virtual Step3(): void                 │ ─── Hook (optional override)
└─────────────────────────────┬───────────┘
                              △
                              │
              ┌───────────────┴───────────────┐
              │                               │
      ┌───────┴────────┐            ┌─────────┴──────┐
      │ ConcreteClassA │            │ ConcreteClassB │
      ├────────────────┤            ├────────────────┤
      │ # Step1()      │            │ # Step1()      │
      │ # Step2()      │            │ # Step2()      │
      │ # Step3()      │            │                │
      └────────────────┘            └────────────────┘
```

### Implementation trong C#

```csharp
// Abstract class with template method
public abstract class DataMiner
{
    // Template method - defines the algorithm skeleton
    public void Mine(string path)
    {
        var file = OpenFile(path);
        var rawData = ExtractData(file);
        var data = ParseData(rawData);
        var analysis = AnalyzeData(data);
        SendReport(analysis);
        CloseFile(file);
        
        // Hook - optional step
        Cleanup();
    }
    
    // Common implementation
    protected virtual void SendReport(AnalysisResult analysis)
    {
        Console.WriteLine($"Sending report: {analysis.Summary}");
        // Send via email, save to database, etc.
    }
    
    // Abstract methods - must be implemented by subclasses
    protected abstract FileHandle OpenFile(string path);
    protected abstract string ExtractData(FileHandle file);
    protected abstract Data ParseData(string rawData);
    protected abstract AnalysisResult AnalyzeData(Data data);
    protected abstract void CloseFile(FileHandle file);
    
    // Hook - optional override
    protected virtual void Cleanup()
    {
        // Default: do nothing
    }
}

// Concrete implementations
public class PdfDataMiner : DataMiner
{
    protected override FileHandle OpenFile(string path)
    {
        Console.WriteLine($"Opening PDF: {path}");
        return new FileHandle { Path = path, Type = "PDF" };
    }
    
    protected override string ExtractData(FileHandle file)
    {
        Console.WriteLine("Extracting text from PDF...");
        return "PDF content here...";
    }
    
    protected override Data ParseData(string rawData)
    {
        Console.WriteLine("Parsing PDF data...");
        return new Data { Content = rawData, Format = "PDF" };
    }
    
    protected override AnalysisResult AnalyzeData(Data data)
    {
        Console.WriteLine("Analyzing PDF data...");
        return new AnalysisResult { Summary = "PDF analysis complete" };
    }
    
    protected override void CloseFile(FileHandle file)
    {
        Console.WriteLine($"Closing PDF: {file.Path}");
    }
}

public class CsvDataMiner : DataMiner
{
    protected override FileHandle OpenFile(string path)
    {
        Console.WriteLine($"Opening CSV: {path}");
        return new FileHandle { Path = path, Type = "CSV" };
    }
    
    protected override string ExtractData(FileHandle file)
    {
        Console.WriteLine("Reading CSV rows...");
        return "col1,col2,col3\nval1,val2,val3";
    }
    
    protected override Data ParseData(string rawData)
    {
        Console.WriteLine("Parsing CSV data...");
        var lines = rawData.Split('\n');
        return new Data 
        { 
            Content = rawData, 
            Format = "CSV",
            RowCount = lines.Length 
        };
    }
    
    protected override AnalysisResult AnalyzeData(Data data)
    {
        Console.WriteLine($"Analyzing {data.RowCount} CSV rows...");
        return new AnalysisResult { Summary = $"CSV analysis: {data.RowCount} rows processed" };
    }
    
    protected override void CloseFile(FileHandle file)
    {
        Console.WriteLine($"Closing CSV: {file.Path}");
    }
    
    // Override hook
    protected override void Cleanup()
    {
        Console.WriteLine("Cleaning up CSV temporary files...");
    }
}

public class JsonDataMiner : DataMiner
{
    protected override FileHandle OpenFile(string path)
    {
        Console.WriteLine($"Opening JSON: {path}");
        return new FileHandle { Path = path, Type = "JSON" };
    }
    
    protected override string ExtractData(FileHandle file)
    {
        Console.WriteLine("Reading JSON content...");
        return "{ \"data\": [1, 2, 3] }";
    }
    
    protected override Data ParseData(string rawData)
    {
        Console.WriteLine("Deserializing JSON...");
        return new Data { Content = rawData, Format = "JSON" };
    }
    
    protected override AnalysisResult AnalyzeData(Data data)
    {
        Console.WriteLine("Analyzing JSON structure...");
        return new AnalysisResult { Summary = "JSON analysis complete" };
    }
    
    protected override void CloseFile(FileHandle file)
    {
        Console.WriteLine($"Closing JSON: {file.Path}");
    }
}

// Usage
Console.WriteLine("=== Mining PDF ===");
var pdfMiner = new PdfDataMiner();
pdfMiner.Mine("document.pdf");

Console.WriteLine("\n=== Mining CSV ===");
var csvMiner = new CsvDataMiner();
csvMiner.Mine("data.csv");

Console.WriteLine("\n=== Mining JSON ===");
var jsonMiner = new JsonDataMiner();
jsonMiner.Mine("config.json");
```

---

## 10.7 State Pattern

### Mục đích
Cho phép object thay đổi behavior khi internal state thay đổi. Object sẽ xuất hiện như thể đã thay đổi class.

### UML Diagram

```
┌────────────────────────────┐
│          Context           │           ┌────────────────────────┐
├────────────────────────────┤           │     <<interface>>      │
│ - state: IState            │──────────▶│         IState         │
├────────────────────────────┤           ├────────────────────────┤
│ + SetState(IState): void   │           │ + Handle(Context): void│
│ + Request(): void          │           └───────────┬────────────┘
└────────────────────────────┘                       △
                                                     │
                                   ┌─────────────────┼─────────────────┐
                                   │                 │                 │
                           ┌───────┴───────┐ ┌───────┴───────┐ ┌───────┴───────┐
                           │  StateA       │ │   StateB      │ │   StateC      │
                           ├───────────────┤ ├───────────────┤ ├───────────────┤
                           │ + Handle(ctx) │ │ + Handle(ctx) │ │ + Handle(ctx) │
                           └───────────────┘ └───────────────┘ └───────────────┘
```

### Implementation trong C#

```csharp
// State interface
public interface IOrderState
{
    void Next(Order order);
    void Previous(Order order);
    void Ship(Order order);
    void Cancel(Order order);
    string GetStatus();
}

// Context
public class Order
{
    private IOrderState _state;
    
    public string OrderId { get; }
    public DateTime CreatedAt { get; }
    public string CustomerEmail { get; set; }
    
    public Order(string orderId)
    {
        OrderId = orderId;
        CreatedAt = DateTime.UtcNow;
        _state = new DraftState();
    }
    
    public void SetState(IOrderState state)
    {
        Console.WriteLine($"Order {OrderId}: {_state.GetStatus()} → {state.GetStatus()}");
        _state = state;
    }
    
    public string GetStatus() => _state.GetStatus();
    
    public void Submit() => _state.Next(this);
    public void Approve() => _state.Next(this);
    public void Reject() => _state.Previous(this);
    public void Ship() => _state.Ship(this);
    public void Cancel() => _state.Cancel(this);
}

// Concrete states
public class DraftState : IOrderState
{
    public void Next(Order order)
    {
        Console.WriteLine("Order submitted for review");
        order.SetState(new PendingApprovalState());
    }
    
    public void Previous(Order order)
    {
        Console.WriteLine("Already in draft state");
    }
    
    public void Ship(Order order)
    {
        Console.WriteLine("Cannot ship draft order");
    }
    
    public void Cancel(Order order)
    {
        Console.WriteLine("Draft order discarded");
        order.SetState(new CancelledState());
    }
    
    public string GetStatus() => "Draft";
}

public class PendingApprovalState : IOrderState
{
    public void Next(Order order)
    {
        Console.WriteLine("Order approved");
        order.SetState(new ApprovedState());
    }
    
    public void Previous(Order order)
    {
        Console.WriteLine("Order rejected, returning to draft");
        order.SetState(new DraftState());
    }
    
    public void Ship(Order order)
    {
        Console.WriteLine("Cannot ship pending order");
    }
    
    public void Cancel(Order order)
    {
        Console.WriteLine("Pending order cancelled");
        order.SetState(new CancelledState());
    }
    
    public string GetStatus() => "Pending Approval";
}

public class ApprovedState : IOrderState
{
    public void Next(Order order)
    {
        Console.WriteLine("Order ready for shipping");
        order.SetState(new ReadyToShipState());
    }
    
    public void Previous(Order order)
    {
        Console.WriteLine("Order returned to pending");
        order.SetState(new PendingApprovalState());
    }
    
    public void Ship(Order order)
    {
        Console.WriteLine("Preparing shipment...");
        order.SetState(new ShippedState());
    }
    
    public void Cancel(Order order)
    {
        Console.WriteLine("Approved order cancelled - requires refund");
        order.SetState(new CancelledState());
    }
    
    public string GetStatus() => "Approved";
}

public class ReadyToShipState : IOrderState
{
    public void Next(Order order)
    {
        Console.WriteLine("Shipping order...");
        order.SetState(new ShippedState());
    }
    
    public void Previous(Order order)
    {
        Console.WriteLine("Cannot go back from ready to ship");
    }
    
    public void Ship(Order order)
    {
        Console.WriteLine("Shipping order...");
        order.SetState(new ShippedState());
    }
    
    public void Cancel(Order order)
    {
        Console.WriteLine("Cannot cancel - order is ready to ship");
    }
    
    public string GetStatus() => "Ready to Ship";
}

public class ShippedState : IOrderState
{
    public void Next(Order order)
    {
        Console.WriteLine("Order delivered!");
        order.SetState(new DeliveredState());
    }
    
    public void Previous(Order order)
    {
        Console.WriteLine("Cannot undo shipment");
    }
    
    public void Ship(Order order)
    {
        Console.WriteLine("Already shipped");
    }
    
    public void Cancel(Order order)
    {
        Console.WriteLine("Cannot cancel shipped order - initiate return instead");
    }
    
    public string GetStatus() => "Shipped";
}

public class DeliveredState : IOrderState
{
    public void Next(Order order)
    {
        Console.WriteLine("Order completed");
    }
    
    public void Previous(Order order)
    {
        Console.WriteLine("Cannot undo delivery");
    }
    
    public void Ship(Order order)
    {
        Console.WriteLine("Already delivered");
    }
    
    public void Cancel(Order order)
    {
        Console.WriteLine("Cannot cancel - order already delivered");
    }
    
    public string GetStatus() => "Delivered";
}

public class CancelledState : IOrderState
{
    public void Next(Order order)
    {
        Console.WriteLine("Cannot proceed - order is cancelled");
    }
    
    public void Previous(Order order)
    {
        Console.WriteLine("Cannot undo cancellation");
    }
    
    public void Ship(Order order)
    {
        Console.WriteLine("Cannot ship cancelled order");
    }
    
    public void Cancel(Order order)
    {
        Console.WriteLine("Already cancelled");
    }
    
    public string GetStatus() => "Cancelled";
}

// Usage
var order = new Order("ORD-001");
Console.WriteLine($"Initial status: {order.GetStatus()}");

order.Submit();    // Draft → Pending Approval
order.Approve();   // Pending Approval → Approved
order.Ship();      // Approved → Shipped
order.Next();      // Shipped → Delivered

Console.WriteLine($"\nFinal status: {order.GetStatus()}");

// Another order flow with cancellation
Console.WriteLine("\n=== Order with cancellation ===");
var order2 = new Order("ORD-002");
order2.Submit();   // Draft → Pending Approval
order2.Cancel();   // Pending Approval → Cancelled
order2.Ship();     // Cannot ship cancelled order
```

---

## 10.8 So sánh Behavioral Patterns

```
┌────────────────────────────────────────────────────────────────────────────┐
│                    BEHAVIORAL PATTERNS COMPARISON                           │
├──────────────────┬─────────────────────────────────────────────────────────┤
│ Pattern          │ Use When                                                │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Strategy         │ Multiple algorithms, select at runtime                  │
│                  │ Avoid conditional statements for algorithm selection    │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Observer         │ One-to-many dependency between objects                  │
│                  │ Object changes need to notify dependents                │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Command          │ Parameterize objects with operations                    │
│                  │ Support undo/redo, queuing, logging                     │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Chain of Resp.   │ Multiple handlers for a request                         │
│                  │ Handler determined at runtime                           │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Template Method  │ Define algorithm skeleton, vary steps                   │
│                  │ Common behavior with customizable steps                 │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ State            │ Object behavior depends on state                        │
│                  │ State transitions are complex                           │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Mediator         │ Complex communication between many objects              │
│                  │ Reduce chaotic dependencies                             │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Iterator         │ Access collection elements without exposing structure   │
│                  │ Support multiple traversals                             │
└──────────────────┴─────────────────────────────────────────────────────────┘
```

## 10.9 Câu hỏi ôn tập

1. Strategy và State pattern khác nhau như thế nào?
2. Khi nào dùng Observer pattern thay vì events?
3. Command pattern hỗ trợ Undo/Redo như thế nào?
4. Chain of Responsibility trong ASP.NET Core Middleware hoạt động ra sao?
5. Template Method và Strategy có thể thay thế cho nhau không?

---
**Tiếp theo**: [Chương 11: Layered Architecture](../05-architecture-patterns/01-layered-architecture.md)
