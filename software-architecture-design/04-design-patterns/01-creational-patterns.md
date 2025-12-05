# Chương 8: Creational Design Patterns

## 8.1 Tổng quan

**Creational Patterns** tập trung vào cách tạo objects. Chúng giúp làm cho hệ thống độc lập với cách objects được tạo ra, composed và represented.

```
┌─────────────────────────────────────────────────────────────────┐
│                   CREATIONAL PATTERNS (GoF)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────┐    Đảm bảo chỉ có một instance            │
│   │   Singleton     │    của class tồn tại                       │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Tạo objects mà không chỉ định          │
│   │ Factory Method  │    class cụ thể                            │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Tạo families of related objects        │
│   │Abstract Factory │    mà không chỉ định concrete classes     │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Xây dựng complex objects               │
│   │     Builder     │    step by step                            │
│   └─────────────────┘                                           │
│                                                                 │
│   ┌─────────────────┐    Tạo objects bằng cách clone            │
│   │    Prototype    │    existing objects                        │
│   └─────────────────┘                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.2 Singleton Pattern

### Mục đích
Đảm bảo một class chỉ có một instance duy nhất và cung cấp global access point.

### UML Diagram

```
┌─────────────────────────────────┐
│          Singleton              │
├─────────────────────────────────┤
│ - instance: Singleton           │
├─────────────────────────────────┤
│ - Singleton()                   │
│ + GetInstance(): Singleton      │
│ + DoSomething(): void           │
└─────────────────────────────────┘
```

### Implementation trong C#

```csharp
// ❌ Not thread-safe
public class SingletonNotSafe
{
    private static SingletonNotSafe _instance;
    
    private SingletonNotSafe() { }
    
    public static SingletonNotSafe Instance
    {
        get
        {
            if (_instance == null)
            {
                _instance = new SingletonNotSafe();
            }
            return _instance;
        }
    }
}

// ✅ Thread-safe with lock (double-checked locking)
public class SingletonThreadSafe
{
    private static SingletonThreadSafe _instance;
    private static readonly object _lock = new object();
    
    private SingletonThreadSafe() { }
    
    public static SingletonThreadSafe Instance
    {
        get
        {
            if (_instance == null)
            {
                lock (_lock)
                {
                    if (_instance == null)
                    {
                        _instance = new SingletonThreadSafe();
                    }
                }
            }
            return _instance;
        }
    }
}

// ✅ Best: Lazy<T> (recommended in .NET)
public sealed class Singleton
{
    private static readonly Lazy<Singleton> _lazy = 
        new Lazy<Singleton>(() => new Singleton());
    
    public static Singleton Instance => _lazy.Value;
    
    private Singleton() 
    { 
        // initialization code
    }
    
    public void DoSomething()
    {
        Console.WriteLine("Singleton doing something");
    }
}

// Usage
Singleton.Instance.DoSomething();
```

### Khi nào sử dụng
- Logger
- Configuration manager
- Connection pool
- Cache manager

### Lưu ý
- Singleton thường bị lạm dụng - cân nhắc dùng Dependency Injection thay thế
- Khó test vì tạo global state
- Trong .NET, ưu tiên đăng ký như singleton trong DI container

```csharp
// Better approach: Register as singleton in DI
services.AddSingleton<ILogger, Logger>();
services.AddSingleton<IConfiguration, Configuration>();
```

---

## 8.3 Factory Method Pattern

### Mục đích
Định nghĩa interface để tạo object, nhưng để subclass quyết định class nào sẽ được instantiate.

### UML Diagram

```
        ┌─────────────────────────┐
        │      <<abstract>>       │
        │        Creator          │
        ├─────────────────────────┤
        │                         │
        ├─────────────────────────┤
        │ + FactoryMethod():      │───────────────────┐
        │   Product {abstract}    │                   │
        │ + Operation(): void     │                   │
        └───────────┬─────────────┘                   │
                    △                                 │
                    │                                 │
      ┌─────────────┴─────────────┐                   │
      │                           │                   │
┌─────┴─────────────┐  ┌──────────┴────────┐          │
│ ConcreteCreatorA  │  │ ConcreteCreatorB  │          │
├───────────────────┤  ├───────────────────┤          │
│                   │  │                   │          │
├───────────────────┤  ├───────────────────┤          │
│ + FactoryMethod() │  │ + FactoryMethod() │          │
│   : ProductA      │  │   : ProductB      │          │
└───────────────────┘  └───────────────────┘          │
                                                      │
                                                      │
        ┌─────────────────────────┐                   │
        │     <<interface>>       │                   │
        │        Product          │◄──────────────────┘
        ├─────────────────────────┤
        │ + Operation(): void     │
        └───────────┬─────────────┘
                    △
                    │
      ┌─────────────┴─────────────┐
      │                           │
┌─────┴─────────────┐  ┌──────────┴────────┐
│    ProductA       │  │    ProductB       │
├───────────────────┤  ├───────────────────┤
│ + Operation()     │  │ + Operation()     │
└───────────────────┘  └───────────────────┘
```

### Implementation trong C#

```csharp
// Product interface
public interface INotification
{
    void Send(string message);
}

// Concrete products
public class EmailNotification : INotification
{
    private readonly string _email;
    
    public EmailNotification(string email)
    {
        _email = email;
    }
    
    public void Send(string message)
    {
        Console.WriteLine($"Sending email to {_email}: {message}");
    }
}

public class SmsNotification : INotification
{
    private readonly string _phone;
    
    public SmsNotification(string phone)
    {
        _phone = phone;
    }
    
    public void Send(string message)
    {
        Console.WriteLine($"Sending SMS to {_phone}: {message}");
    }
}

public class PushNotification : INotification
{
    private readonly string _deviceToken;
    
    public PushNotification(string deviceToken)
    {
        _deviceToken = deviceToken;
    }
    
    public void Send(string message)
    {
        Console.WriteLine($"Sending push to {_deviceToken}: {message}");
    }
}

// Creator (Factory) interface
public interface INotificationFactory
{
    INotification CreateNotification(string recipient);
}

// Concrete factories
public class EmailNotificationFactory : INotificationFactory
{
    public INotification CreateNotification(string recipient)
    {
        return new EmailNotification(recipient);
    }
}

public class SmsNotificationFactory : INotificationFactory
{
    public INotification CreateNotification(string recipient)
    {
        return new SmsNotification(recipient);
    }
}

public class PushNotificationFactory : INotificationFactory
{
    public INotification CreateNotification(string recipient)
    {
        return new PushNotification(recipient);
    }
}

// Usage
public class NotificationService
{
    private readonly INotificationFactory _factory;
    
    public NotificationService(INotificationFactory factory)
    {
        _factory = factory;
    }
    
    public void Notify(string recipient, string message)
    {
        var notification = _factory.CreateNotification(recipient);
        notification.Send(message);
    }
}

// Client code
var emailService = new NotificationService(new EmailNotificationFactory());
emailService.Notify("user@example.com", "Hello!");

var smsService = new NotificationService(new SmsNotificationFactory());
smsService.Notify("+1234567890", "Hello!");
```

### Simple Factory (không phải GoF pattern)

```csharp
// Simple factory - không phải pattern, nhưng hữu ích
public static class NotificationFactory
{
    public static INotification Create(NotificationType type, string recipient)
    {
        return type switch
        {
            NotificationType.Email => new EmailNotification(recipient),
            NotificationType.Sms => new SmsNotification(recipient),
            NotificationType.Push => new PushNotification(recipient),
            _ => throw new ArgumentException($"Unknown type: {type}")
        };
    }
}

public enum NotificationType
{
    Email,
    Sms,
    Push
}
```

---

## 8.4 Abstract Factory Pattern

### Mục đích
Cung cấp interface để tạo families of related objects mà không chỉ định concrete classes.

### UML Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                                                                 │
│    ┌──────────────────────────┐                                                 │
│    │    <<interface>>         │                                                 │
│    │   IUIComponentFactory    │                                                 │
│    ├──────────────────────────┤                                                 │
│    │ + CreateButton(): IButton│                                                 │
│    │ + CreateTextBox(): ITextBox                                                │
│    │ + CreateCheckbox(): ICheckbox                                              │
│    └────────────┬─────────────┘                                                 │
│                 △                                                               │
│     ┌───────────┴───────────┐                                                   │
│     │                       │                                                   │
│ ┌───┴───────────────┐  ┌────┴──────────────┐                                    │
│ │ WindowsUIFactory  │  │   MacUIFactory    │                                    │
│ ├───────────────────┤  ├───────────────────┤                                    │
│ │ +CreateButton()   │  │ +CreateButton()   │                                    │
│ │ +CreateTextBox()  │  │ +CreateTextBox()  │                                    │
│ │ +CreateCheckbox() │  │ +CreateCheckbox() │                                    │
│ └───────────────────┘  └───────────────────┘                                    │
│         │                        │                                              │
│         │ creates                │ creates                                      │
│         ▼                        ▼                                              │
│  ┌──────────────┐         ┌──────────────┐                                      │
│  │WindowsButton │         │  MacButton   │                                      │
│  │WindowsTextBox│         │  MacTextBox  │                                      │
│  │WindowsCheck  │         │  MacCheckbox │                                      │
│  └──────────────┘         └──────────────┘                                      │
│         │                        │                                              │
│         └────────────┬───────────┘                                              │
│                      ▼                                                          │
│              ┌──────────────┐                                                   │
│              │ <<interface>>│                                                   │
│              │   IButton    │                                                   │
│              │   ITextBox   │                                                   │
│              │   ICheckbox  │                                                   │
│              └──────────────┘                                                   │
│                                                                                 │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Implementation trong C#

```csharp
// Abstract Products
public interface IButton
{
    void Render();
    void OnClick(Action action);
}

public interface ITextBox
{
    void Render();
    string GetText();
    void SetText(string text);
}

public interface ICheckbox
{
    void Render();
    bool IsChecked { get; set; }
}

// Abstract Factory
public interface IUIComponentFactory
{
    IButton CreateButton(string text);
    ITextBox CreateTextBox(string placeholder);
    ICheckbox CreateCheckbox(string label);
}

// Concrete Products - Windows
public class WindowsButton : IButton
{
    private readonly string _text;
    private Action _onClick;
    
    public WindowsButton(string text) => _text = text;
    
    public void Render() => Console.WriteLine($"[Windows Button: {_text}]");
    public void OnClick(Action action) => _onClick = action;
}

public class WindowsTextBox : ITextBox
{
    private string _text = "";
    
    public void Render() => Console.WriteLine($"|Windows TextBox: {_text}|");
    public string GetText() => _text;
    public void SetText(string text) => _text = text;
}

public class WindowsCheckbox : ICheckbox
{
    public bool IsChecked { get; set; }
    public void Render() => Console.WriteLine($"[{(IsChecked ? "X" : " ")}] Windows Checkbox");
}

// Concrete Products - Mac
public class MacButton : IButton
{
    private readonly string _text;
    private Action _onClick;
    
    public MacButton(string text) => _text = text;
    
    public void Render() => Console.WriteLine($"(Mac Button: {_text})");
    public void OnClick(Action action) => _onClick = action;
}

public class MacTextBox : ITextBox
{
    private string _text = "";
    
    public void Render() => Console.WriteLine($"⌘ Mac TextBox: {_text} ⌘");
    public string GetText() => _text;
    public void SetText(string text) => _text = text;
}

public class MacCheckbox : ICheckbox
{
    public bool IsChecked { get; set; }
    public void Render() => Console.WriteLine($"({(IsChecked ? "✓" : " ")}) Mac Checkbox");
}

// Concrete Factories
public class WindowsUIFactory : IUIComponentFactory
{
    public IButton CreateButton(string text) => new WindowsButton(text);
    public ITextBox CreateTextBox(string placeholder) => new WindowsTextBox();
    public ICheckbox CreateCheckbox(string label) => new WindowsCheckbox();
}

public class MacUIFactory : IUIComponentFactory
{
    public IButton CreateButton(string text) => new MacButton(text);
    public ITextBox CreateTextBox(string placeholder) => new MacTextBox();
    public ICheckbox CreateCheckbox(string label) => new MacCheckbox();
}

// Client code
public class LoginForm
{
    private readonly IButton _loginButton;
    private readonly ITextBox _usernameTextBox;
    private readonly ITextBox _passwordTextBox;
    private readonly ICheckbox _rememberMeCheckbox;
    
    public LoginForm(IUIComponentFactory factory)
    {
        _usernameTextBox = factory.CreateTextBox("Username");
        _passwordTextBox = factory.CreateTextBox("Password");
        _loginButton = factory.CreateButton("Login");
        _rememberMeCheckbox = factory.CreateCheckbox("Remember me");
    }
    
    public void Render()
    {
        Console.WriteLine("=== Login Form ===");
        _usernameTextBox.Render();
        _passwordTextBox.Render();
        _rememberMeCheckbox.Render();
        _loginButton.Render();
    }
}

// Usage
IUIComponentFactory factory = RuntimeInformation.IsOSPlatform(OSPlatform.Windows) 
    ? new WindowsUIFactory() 
    : new MacUIFactory();

var loginForm = new LoginForm(factory);
loginForm.Render();
```

### So sánh Factory Method vs Abstract Factory

| Aspect | Factory Method | Abstract Factory |
|--------|----------------|------------------|
| Purpose | Tạo một product | Tạo family of products |
| Inheritance | Sử dụng inheritance | Sử dụng composition |
| Products | Một loại product | Nhiều loại related products |
| Flexibility | Subclass quyết định | Factory object quyết định |

---

## 8.5 Builder Pattern

### Mục đích
Tách biệt việc construction của complex object khỏi representation, cho phép cùng một construction process tạo ra different representations.

### UML Diagram

```
┌───────────────────┐         ┌────────────────────────────┐
│     Director      │         │     <<interface>>          │
├───────────────────┤         │        IBuilder            │
│                   │         ├────────────────────────────┤
├───────────────────┤    uses │ + BuildPartA(): IBuilder   │
│ + Construct()     │────────▶│ + BuildPartB(): IBuilder   │
└───────────────────┘         │ + BuildPartC(): IBuilder   │
                              │ + Build(): Product         │
                              └─────────────┬──────────────┘
                                            △
                                            │
                        ┌───────────────────┼───────────────────┐
                        │                   │                   │
               ┌────────┴───────┐  ┌────────┴───────┐  ┌────────┴───────┐
               │ ConcreteBuilder│  │ ConcreteBuilder│  │ ConcreteBuilder│
               │       A        │  │       B        │  │       C        │
               └────────────────┘  └────────────────┘  └────────────────┘
```

### Implementation trong C#

```csharp
// Product
public class Email
{
    public string From { get; set; }
    public List<string> To { get; set; } = new();
    public List<string> Cc { get; set; } = new();
    public List<string> Bcc { get; set; } = new();
    public string Subject { get; set; }
    public string Body { get; set; }
    public bool IsHtml { get; set; }
    public List<string> Attachments { get; set; } = new();
    public EmailPriority Priority { get; set; } = EmailPriority.Normal;
    
    public override string ToString()
    {
        return $"From: {From}\nTo: {string.Join(", ", To)}\nSubject: {Subject}\nBody: {Body}";
    }
}

public enum EmailPriority { Low, Normal, High }

// Builder
public class EmailBuilder
{
    private readonly Email _email = new();
    
    public EmailBuilder From(string address)
    {
        _email.From = address;
        return this;
    }
    
    public EmailBuilder To(string address)
    {
        _email.To.Add(address);
        return this;
    }
    
    public EmailBuilder To(IEnumerable<string> addresses)
    {
        _email.To.AddRange(addresses);
        return this;
    }
    
    public EmailBuilder Cc(string address)
    {
        _email.Cc.Add(address);
        return this;
    }
    
    public EmailBuilder Bcc(string address)
    {
        _email.Bcc.Add(address);
        return this;
    }
    
    public EmailBuilder Subject(string subject)
    {
        _email.Subject = subject;
        return this;
    }
    
    public EmailBuilder Body(string body, bool isHtml = false)
    {
        _email.Body = body;
        _email.IsHtml = isHtml;
        return this;
    }
    
    public EmailBuilder HtmlBody(string htmlBody)
    {
        _email.Body = htmlBody;
        _email.IsHtml = true;
        return this;
    }
    
    public EmailBuilder Attach(string filePath)
    {
        _email.Attachments.Add(filePath);
        return this;
    }
    
    public EmailBuilder WithPriority(EmailPriority priority)
    {
        _email.Priority = priority;
        return this;
    }
    
    public Email Build()
    {
        // Validation
        if (string.IsNullOrEmpty(_email.From))
            throw new InvalidOperationException("From address is required");
            
        if (!_email.To.Any())
            throw new InvalidOperationException("At least one recipient is required");
            
        if (string.IsNullOrEmpty(_email.Subject))
            throw new InvalidOperationException("Subject is required");
            
        return _email;
    }
}

// Usage with fluent API
var email = new EmailBuilder()
    .From("sender@example.com")
    .To("recipient@example.com")
    .To("another@example.com")
    .Cc("cc@example.com")
    .Subject("Meeting Tomorrow")
    .HtmlBody("<h1>Reminder</h1><p>Don't forget our meeting at 10 AM</p>")
    .WithPriority(EmailPriority.High)
    .Attach("/path/to/agenda.pdf")
    .Build();

Console.WriteLine(email);
```

### Builder với Director

```csharp
// Director - định nghĩa các cấu hình phổ biến
public class EmailDirector
{
    private readonly EmailBuilder _builder = new();
    
    public Email BuildWelcomeEmail(string recipientEmail, string recipientName)
    {
        return _builder
            .From("noreply@company.com")
            .To(recipientEmail)
            .Subject($"Welcome, {recipientName}!")
            .HtmlBody($@"
                <h1>Welcome to Our Platform</h1>
                <p>Hello {recipientName},</p>
                <p>Thank you for joining us!</p>
            ")
            .Build();
    }
    
    public Email BuildPasswordResetEmail(string recipientEmail, string resetLink)
    {
        return _builder
            .From("security@company.com")
            .To(recipientEmail)
            .Subject("Password Reset Request")
            .HtmlBody($@"
                <h1>Password Reset</h1>
                <p>Click the link below to reset your password:</p>
                <a href='{resetLink}'>Reset Password</a>
                <p>This link expires in 24 hours.</p>
            ")
            .WithPriority(EmailPriority.High)
            .Build();
    }
    
    public Email BuildOrderConfirmation(string recipientEmail, Order order)
    {
        return _builder
            .From("orders@company.com")
            .To(recipientEmail)
            .Subject($"Order Confirmation #{order.Id}")
            .HtmlBody($@"
                <h1>Order Confirmed</h1>
                <p>Thank you for your order!</p>
                <p>Order ID: {order.Id}</p>
                <p>Total: {order.Total:C}</p>
            ")
            .Attach($"/orders/{order.Id}/invoice.pdf")
            .Build();
    }
}
```

### Builder trong .NET BCL

```csharp
// StringBuilder - classic builder
var sb = new StringBuilder();
sb.Append("Hello")
  .Append(" ")
  .Append("World")
  .AppendLine("!")
  .ToString();

// ConfigurationBuilder
var config = new ConfigurationBuilder()
    .SetBasePath(Directory.GetCurrentDirectory())
    .AddJsonFile("appsettings.json", optional: false)
    .AddJsonFile($"appsettings.{env}.json", optional: true)
    .AddEnvironmentVariables()
    .Build();

// HostBuilder
Host.CreateDefaultBuilder(args)
    .ConfigureWebHostDefaults(webBuilder =>
    {
        webBuilder.UseStartup<Startup>();
    })
    .Build();
```

---

## 8.6 Prototype Pattern

### Mục đích
Tạo objects mới bằng cách clone existing objects, tránh overhead của việc tạo mới từ đầu.

### UML Diagram

```
┌─────────────────────────┐
│    <<interface>>        │
│      IPrototype         │
├─────────────────────────┤
│ + Clone(): IPrototype   │
└───────────┬─────────────┘
            △
            │
┌───────────┴───────────┐
│                       │
│   ConcretePrototype   │
├───────────────────────┤
│ - field1: Type        │
│ - field2: Type        │
├───────────────────────┤
│ + Clone(): IPrototype │
└───────────────────────┘
```

### Implementation trong C#

```csharp
// Prototype interface
public interface IPrototype<T>
{
    T Clone();
    T DeepClone();
}

// Concrete prototype
public class Document : IPrototype<Document>
{
    public string Title { get; set; }
    public string Content { get; set; }
    public List<string> Authors { get; set; } = new();
    public DocumentMetadata Metadata { get; set; }
    public DateTime CreatedAt { get; set; }
    
    // Shallow clone - copies references
    public Document Clone()
    {
        return (Document)this.MemberwiseClone();
    }
    
    // Deep clone - creates new instances of referenced objects
    public Document DeepClone()
    {
        var clone = (Document)this.MemberwiseClone();
        clone.Authors = new List<string>(this.Authors);
        clone.Metadata = new DocumentMetadata
        {
            Version = this.Metadata.Version,
            Tags = new List<string>(this.Metadata.Tags)
        };
        return clone;
    }
}

public class DocumentMetadata
{
    public int Version { get; set; }
    public List<string> Tags { get; set; } = new();
}

// Usage
var originalDoc = new Document
{
    Title = "Design Patterns",
    Content = "Content here...",
    Authors = new List<string> { "Author 1", "Author 2" },
    Metadata = new DocumentMetadata 
    { 
        Version = 1, 
        Tags = new List<string> { "programming", "patterns" } 
    },
    CreatedAt = DateTime.Now
};

// Shallow clone - Authors list is shared!
var shallowClone = originalDoc.Clone();
shallowClone.Title = "Design Patterns - Copy";
shallowClone.Authors.Add("Author 3"); // Also adds to original!

// Deep clone - completely independent
var deepClone = originalDoc.DeepClone();
deepClone.Title = "Design Patterns - Deep Copy";
deepClone.Authors.Add("Author 4"); // Only in clone
```

### Sử dụng JSON cho Deep Clone

```csharp
using System.Text.Json;

public static class CloneExtensions
{
    public static T DeepClone<T>(this T source)
    {
        var json = JsonSerializer.Serialize(source);
        return JsonSerializer.Deserialize<T>(json);
    }
}

// Usage
var clone = originalDoc.DeepClone();
```

### Prototype Registry

```csharp
public class DocumentPrototypeRegistry
{
    private readonly Dictionary<string, Document> _prototypes = new();
    
    public void Register(string key, Document prototype)
    {
        _prototypes[key] = prototype;
    }
    
    public Document Create(string key)
    {
        if (!_prototypes.TryGetValue(key, out var prototype))
            throw new KeyNotFoundException($"Prototype '{key}' not found");
            
        return prototype.DeepClone();
    }
}

// Usage
var registry = new DocumentPrototypeRegistry();

// Register prototypes
registry.Register("report", new Document 
{ 
    Title = "Report Template",
    Content = "## Executive Summary\n\n## Details\n\n## Conclusion"
});

registry.Register("memo", new Document 
{ 
    Title = "Memo Template",
    Content = "TO:\nFROM:\nDATE:\nSUBJECT:\n\n"
});

// Create from prototype
var newReport = registry.Create("report");
newReport.Title = "Q1 2024 Report";
```

---

## 8.7 So sánh Creational Patterns

```
┌────────────────────────────────────────────────────────────────────────────┐
│                    CREATIONAL PATTERNS COMPARISON                           │
├──────────────────┬─────────────────────────────────────────────────────────┤
│ Pattern          │ Use When                                                │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Singleton        │ Exactly one instance needed                             │
│                  │ Global access point required                            │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Factory Method   │ Class doesn't know what objects to create               │
│                  │ Subclasses should specify the objects                   │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Abstract Factory │ Multiple families of related products                   │
│                  │ Products designed to work together                      │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Builder          │ Complex object with many optional parts                 │
│                  │ Step-by-step construction needed                        │
├──────────────────┼─────────────────────────────────────────────────────────┤
│ Prototype        │ Creating object is expensive                            │
│                  │ Objects differ only in state                            │
└──────────────────┴─────────────────────────────────────────────────────────┘
```

## 8.8 Câu hỏi ôn tập

1. Tại sao Singleton pattern thường bị coi là anti-pattern?
2. Factory Method và Abstract Factory khác nhau như thế nào?
3. Khi nào nên dùng Builder thay vì constructor với nhiều parameters?
4. Shallow clone và Deep clone khác nhau thế nào?
5. Cho một scenario và chọn creational pattern phù hợp?

---
**Tiếp theo**: [Chương 9: Structural Patterns](./02-structural-patterns.md)
