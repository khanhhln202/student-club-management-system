# Chương 7: Use Case Modeling

## 7.1 Tổng quan về Use Cases

### Use Case là gì?

**Use Case** mô tả một tương tác giữa actor và hệ thống để đạt được một mục tiêu cụ thể. Use Case là công cụ quan trọng để:
- Thu thập requirements
- Giao tiếp với stakeholders
- Làm cơ sở cho testing

```
┌─────────────────────────────────────────────────────────────────┐
│                    USE CASE COMPONENTS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   Actor                  Một người hoặc hệ thống tương tác      │
│                          với hệ thống của chúng ta              │
│                                                                 │
│   Use Case              Một sequence of actions mang lại        │
│                          giá trị cho actor                       │
│                                                                 │
│   Scenario              Một instance cụ thể của use case        │
│                          (một path through the use case)        │
│                                                                 │
│   Pre-conditions        Điều kiện phải đúng trước khi           │
│                          use case bắt đầu                        │
│                                                                 │
│   Post-conditions       Điều kiện phải đúng sau khi             │
│                          use case kết thúc                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 7.2 Actors

### Các loại Actors

```
PRIMARY ACTOR:                    SECONDARY ACTOR:
(Initiates the use case)          (Provides a service)

   O                                    ┌───────────┐
  /|\  Customer                         │  Payment  │
  / \                                   │  Gateway  │
                                        └───────────┘

   O                                    ┌───────────┐
  /|\  Admin                            │   Email   │
  / \                                   │  Service  │
                                        └───────────┘

SYSTEM ACTOR:                     TIME-BASED ACTOR:
(Another system)                  (Scheduled tasks)

  ┌───────────┐                         ⏰
  │  CRM      │                      Scheduler
  │  System   │
  └───────────┘
```

### Xác định Actors

Đặt câu hỏi:
1. Ai sử dụng hệ thống?
2. Ai cung cấp thông tin cho hệ thống?
3. Ai nhận thông tin từ hệ thống?
4. Hệ thống nào khác tương tác với hệ thống này?
5. Có tác vụ tự động theo thời gian không?

## 7.3 Viết Use Case Specification

### Template Use Case Specification

```
╔═══════════════════════════════════════════════════════════════════╗
║                     USE CASE SPECIFICATION                         ║
╠═══════════════════════════════════════════════════════════════════╣
║                                                                   ║
║  Use Case ID:      UC-001                                         ║
║  Use Case Name:    Place Order                                    ║
║  Version:          1.0                                            ║
║  Last Updated:     2024-01-15                                     ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  BRIEF DESCRIPTION                                                ║
║  Customer places an order for products in their shopping cart.    ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  ACTORS                                                           ║
║  Primary:    Customer                                             ║
║  Secondary:  Payment Gateway, Inventory System                    ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  PRECONDITIONS                                                    ║
║  1. Customer is logged in                                         ║
║  2. Customer has at least one item in cart                        ║
║  3. Payment Gateway is available                                  ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  POSTCONDITIONS                                                   ║
║  Success:                                                         ║
║  1. Order is created with status "Confirmed"                      ║
║  2. Payment is processed                                          ║
║  3. Inventory is updated                                          ║
║  4. Confirmation email is sent                                    ║
║                                                                   ║
║  Failure:                                                         ║
║  1. Order is not created or marked as "Failed"                    ║
║  2. Payment is refunded if charged                                ║
║  3. Cart remains unchanged                                        ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  BASIC FLOW (Main Success Scenario)                               ║
║                                                                   ║
║  1. Customer clicks "Checkout"                                    ║
║  2. System displays order summary                                 ║
║  3. Customer confirms shipping address                            ║
║  4. Customer selects payment method                               ║
║  5. Customer confirms order                                       ║
║  6. System validates order details                                ║
║  7. System reserves inventory                                     ║
║  8. System processes payment                                      ║
║  9. System creates order record                                   ║
║  10. System sends confirmation email                              ║
║  11. System displays order confirmation                           ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  ALTERNATIVE FLOWS                                                ║
║                                                                   ║
║  3a. Customer wants to add new address:                           ║
║      3a1. Customer clicks "Add New Address"                       ║
║      3a2. System displays address form                            ║
║      3a3. Customer enters address details                         ║
║      3a4. System validates address                                ║
║      3a5. Return to step 3                                        ║
║                                                                   ║
║  4a. Customer wants to use saved payment method:                  ║
║      4a1. Customer selects from saved methods                     ║
║      4a2. Continue to step 5                                      ║
║                                                                   ║
║  4b. Customer wants to add new payment method:                    ║
║      4b1. Customer enters payment details                         ║
║      4b2. System validates payment info                           ║
║      4b3. Continue to step 5                                      ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  EXCEPTION FLOWS                                                  ║
║                                                                   ║
║  6a. Order validation fails:                                      ║
║      6a1. System displays validation errors                       ║
║      6a2. Customer corrects information                           ║
║      6a3. Return to step 5                                        ║
║                                                                   ║
║  7a. Insufficient inventory:                                      ║
║      7a1. System displays out-of-stock message                    ║
║      7a2. System offers alternatives                              ║
║      7a3. Customer modifies cart or cancels                       ║
║      7a4. Return to step 2 or end                                 ║
║                                                                   ║
║  8a. Payment fails:                                               ║
║      8a1. System displays payment error                           ║
║      8a2. System releases reserved inventory                      ║
║      8a3. Customer tries different payment method                 ║
║      8a4. Return to step 4 or end                                 ║
║                                                                   ║
║  8b. Payment timeout:                                             ║
║      8b1. System retries payment (max 3 times)                    ║
║      8b2. If still fails, go to 8a                                ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  BUSINESS RULES                                                   ║
║                                                                   ║
║  BR-001: Minimum order amount is $10                              ║
║  BR-002: Free shipping for orders over $50                        ║
║  BR-003: Maximum 10 items per order                               ║
║  BR-004: Payment must be completed within 15 minutes              ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  SPECIAL REQUIREMENTS                                             ║
║                                                                   ║
║  - Response time: < 3 seconds for each step                       ║
║  - Payment processing must be PCI-DSS compliant                   ║
║  - Support multiple currencies                                    ║
║                                                                   ║
╠═══════════════════════════════════════════════════════════════════╣
║  FREQUENCY                                                        ║
║                                                                   ║
║  Expected: 1000 orders per day                                    ║
║  Peak: 5000 orders per day (during sales)                         ║
║                                                                   ║
╚═══════════════════════════════════════════════════════════════════╝
```

## 7.4 Use Case Levels

### Alistair Cockburn's Levels

```
                    ☁️ Summary Level (Cloud)
                       Very high-level, business goals
                       Example: "Manage Customer Relationship"
                            │
                            ▼
                    🌊 User Goal Level (Sea Level)
                       Most common, user's primary goals
                       Example: "Place Order", "Register Account"
                            │
                            ▼
                    🐟 Subfunction Level (Fish)
                       Supporting functions, often included
                       Example: "Validate Credit Card", "Calculate Tax"


Best Practice:
- Focus on Sea Level use cases for requirements
- Cloud level for context/scope
- Fish level can be included use cases
```

## 7.5 Mối quan hệ giữa Use Cases

### Include Relationship

```
Khi một use case LUÔN LUÔN sử dụng functionality của use case khác:

    ╭────────────────╮
    │  Place Order   │
    ╰───────┬────────╯
            │
            │ <<include>>
            ▼
    ╭────────────────╮
    │ Validate       │
    │ Payment        │
    ╰────────────────╯

Code analogy: như gọi một function bắt buộc
```

### Extend Relationship

```
Khi một use case CÓ THỂ mở rộng functionality của use case khác:

    ╭────────────────╮
    │  Place Order   │
    ╰───────┬────────╯
            △
            │ <<extend>>
            │ [if has coupon]
    ╭───────┴────────╮
    │ Apply Coupon   │
    ╰────────────────╯

Code analogy: như một optional plugin hoặc hook
```

### Generalization

```
Khi nhiều use cases có behavior chung:

            ╭────────────────╮
            │ Make Payment   │
            ╰───────┬────────╯
                    △
         ┌──────────┼──────────┐
         │          │          │
    ╭────┴─────╮ ╭──┴──────╮ ╭─┴───────────╮
    │ Pay by   │ │ Pay by  │ │ Pay by      │
    │ Credit   │ │ PayPal  │ │ Bank        │
    │ Card     │ │         │ │ Transfer    │
    ╰──────────╯ ╰─────────╯ ╰─────────────╯
```

## 7.6 Best Practices

### DO's ✅

```
1. Use active verbs for use case names
   ✅ "Place Order"
   ✅ "Register Account"
   ✅ "Generate Report"

2. Focus on WHAT, not HOW
   ✅ "System validates payment"
   ❌ "System calls PaymentValidator.Validate() method"

3. Write from user's perspective
   ✅ "Customer enters shipping address"
   ❌ "ShippingAddressController receives POST request"

4. Keep steps atomic and testable
   ✅ "Customer clicks Submit"
   ✅ "System validates form"
   ❌ "Customer fills form and submits and system validates"

5. Number the steps clearly
   1. First step
   2. Second step
   3. Third step
```

### DON'Ts ❌

```
1. Don't use technical jargon
   ❌ "System sends HTTP 200 response"
   ✅ "System displays success message"

2. Don't describe UI details
   ❌ "Customer clicks the blue Submit button"
   ✅ "Customer confirms the action"

3. Don't mix levels of abstraction
   ❌ Step 1: Customer logs in
   ❌ Step 2: System executes SQL query
   ✅ Keep consistent abstraction level

4. Don't forget alternative/exception flows
   Exception flows are where bugs hide!

5. Don't make use cases too long (> 15 steps)
   Consider breaking into smaller use cases
```

## 7.7 From Use Case to Code

### Mapping Use Case to .NET Implementation

```
Use Case: Place Order

Step 6: System validates order details
Step 7: System reserves inventory
Step 8: System processes payment
Step 9: System creates order record
Step 10: System sends confirmation email
```

```csharp
// Application Layer - Use Case Implementation
public class PlaceOrderUseCase
{
    private readonly IOrderValidator _validator;
    private readonly IInventoryService _inventoryService;
    private readonly IPaymentService _paymentService;
    private readonly IOrderRepository _orderRepository;
    private readonly IEmailService _emailService;
    
    public PlaceOrderUseCase(
        IOrderValidator validator,
        IInventoryService inventoryService,
        IPaymentService paymentService,
        IOrderRepository orderRepository,
        IEmailService emailService)
    {
        _validator = validator;
        _inventoryService = inventoryService;
        _paymentService = paymentService;
        _orderRepository = orderRepository;
        _emailService = emailService;
    }
    
    public async Task<PlaceOrderResult> ExecuteAsync(PlaceOrderCommand command)
    {
        // Step 6: System validates order details
        var validationResult = await _validator.ValidateAsync(command);
        if (!validationResult.IsValid)
            return PlaceOrderResult.ValidationFailed(validationResult.Errors);
        
        // Step 7: System reserves inventory
        var reservation = await _inventoryService.ReserveAsync(command.Items);
        if (!reservation.IsSuccess)
            return PlaceOrderResult.InsufficientInventory(reservation.UnavailableItems);
        
        try
        {
            // Step 8: System processes payment
            var paymentResult = await _paymentService.ProcessAsync(
                command.PaymentDetails, 
                command.TotalAmount);
                
            if (!paymentResult.IsSuccess)
            {
                await _inventoryService.ReleaseReservationAsync(reservation.Id);
                return PlaceOrderResult.PaymentFailed(paymentResult.Error);
            }
            
            // Step 9: System creates order record
            var order = Order.Create(
                command.CustomerId,
                command.Items,
                command.ShippingAddress,
                paymentResult.TransactionId);
                
            await _orderRepository.AddAsync(order);
            
            // Step 10: System sends confirmation email
            await _emailService.SendOrderConfirmationAsync(
                command.CustomerEmail, 
                order);
            
            return PlaceOrderResult.Success(order.Id);
        }
        catch (Exception ex)
        {
            // Exception handling
            await _inventoryService.ReleaseReservationAsync(reservation.Id);
            throw;
        }
    }
}

// Command object
public record PlaceOrderCommand(
    Guid CustomerId,
    string CustomerEmail,
    List<OrderItemDto> Items,
    AddressDto ShippingAddress,
    PaymentDetailsDto PaymentDetails,
    decimal TotalAmount
);

// Result object
public class PlaceOrderResult
{
    public bool IsSuccess { get; private set; }
    public Guid? OrderId { get; private set; }
    public string? Error { get; private set; }
    public PlaceOrderFailureReason? FailureReason { get; private set; }
    
    public static PlaceOrderResult Success(Guid orderId) => 
        new() { IsSuccess = true, OrderId = orderId };
        
    public static PlaceOrderResult ValidationFailed(IEnumerable<string> errors) =>
        new() { IsSuccess = false, Error = string.Join(", ", errors), 
                FailureReason = PlaceOrderFailureReason.ValidationFailed };
                
    public static PlaceOrderResult InsufficientInventory(IEnumerable<string> items) =>
        new() { IsSuccess = false, Error = $"Out of stock: {string.Join(", ", items)}", 
                FailureReason = PlaceOrderFailureReason.InsufficientInventory };
                
    public static PlaceOrderResult PaymentFailed(string error) =>
        new() { IsSuccess = false, Error = error, 
                FailureReason = PlaceOrderFailureReason.PaymentFailed };
}

public enum PlaceOrderFailureReason
{
    ValidationFailed,
    InsufficientInventory,
    PaymentFailed
}
```

### Writing Tests from Use Case

```csharp
public class PlaceOrderUseCaseTests
{
    // Test Basic Flow
    [Fact]
    public async Task PlaceOrder_Success_WhenAllStepsPass()
    {
        // Arrange - Setup mocks for happy path
        // ...
        
        // Act
        var result = await _useCase.ExecuteAsync(command);
        
        // Assert
        result.IsSuccess.Should().BeTrue();
        result.OrderId.Should().NotBeNull();
    }
    
    // Test Exception Flow 7a: Insufficient inventory
    [Fact]
    public async Task PlaceOrder_Fails_WhenInsufficientInventory()
    {
        // Arrange
        _inventoryService
            .Setup(x => x.ReserveAsync(It.IsAny<List<OrderItem>>()))
            .ReturnsAsync(ReservationResult.Failed(new[] { "Product A" }));
        
        // Act
        var result = await _useCase.ExecuteAsync(command);
        
        // Assert
        result.IsSuccess.Should().BeFalse();
        result.FailureReason.Should().Be(PlaceOrderFailureReason.InsufficientInventory);
    }
    
    // Test Exception Flow 8a: Payment fails
    [Fact]
    public async Task PlaceOrder_ReleasesInventory_WhenPaymentFails()
    {
        // Arrange
        var reservationId = Guid.NewGuid();
        _inventoryService
            .Setup(x => x.ReserveAsync(It.IsAny<List<OrderItem>>()))
            .ReturnsAsync(ReservationResult.Success(reservationId));
            
        _paymentService
            .Setup(x => x.ProcessAsync(It.IsAny<PaymentDetails>(), It.IsAny<decimal>()))
            .ReturnsAsync(PaymentResult.Failed("Card declined"));
        
        // Act
        var result = await _useCase.ExecuteAsync(command);
        
        // Assert
        result.IsSuccess.Should().BeFalse();
        _inventoryService.Verify(
            x => x.ReleaseReservationAsync(reservationId), 
            Times.Once);
    }
}
```

## 7.8 Câu hỏi ôn tập

1. Phân biệt Primary Actor và Secondary Actor?
2. Include và Extend khác nhau như thế nào?
3. Basic Flow và Alternative Flow là gì?
4. Tại sao Exception Flow quan trọng?
5. Làm thế nào để map Use Case sang code?

## 7.9 Bài tập thực hành

### Bài 1: Viết Use Case Specification
Viết Use Case Specification đầy đủ cho "User Registration" với:
- Email verification
- Password strength validation
- Terms and conditions acceptance

### Bài 2: Identify Actors
Xác định tất cả actors cho hệ thống "Online Banking" và phân loại chúng.

### Bài 3: Use Case to Code
Chuyển đổi Use Case "Withdraw Money from ATM" thành C# implementation.

---
**Tiếp theo**: [Chương 8: Creational Patterns](../04-design-patterns/01-creational-patterns.md)
