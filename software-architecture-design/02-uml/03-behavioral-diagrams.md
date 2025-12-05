# Chương 6: Behavioral Diagrams (Sơ đồ Hành vi)

## 6.1 Sequence Diagram

Sequence Diagram mô tả tương tác giữa các objects theo thứ tự thời gian.

### 6.1.1 Các thành phần cơ bản

```
┌─────────┐          ┌─────────┐          ┌─────────┐
│ Actor   │          │ Object1 │          │ Object2 │
└────┬────┘          └────┬────┘          └────┬────┘
     │                    │                    │
     │  1. message()      │                    │
     │───────────────────▶│                    │
     │                    │  2. call()         │
     │                    │───────────────────▶│
     │                    │                    │
     │                    │  3. return         │
     │                    │◀─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
     │  4. response       │                    │
     │◀─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                    │
     │                    │                    │
```

### 6.1.2 Notation chi tiết

```
LIFELINE (Đường sống):
┌─────────┐
│  :User  │
└────┬────┘
     │
     │  ← Lifeline
     │
     │

ACTIVATION BAR (Thanh kích hoạt):
     │
     ┼─┐
     │ │ ← Object đang xử lý
     │ │
     ┼─┘
     │

MESSAGE TYPES:
─────────────────▶  Synchronous message (chờ response)
─ ─ ─ ─ ─ ─ ─ ─ ▶  Asynchronous message (không chờ)
◀─ ─ ─ ─ ─ ─ ─ ─   Return message
─────────────────▶  Self-call
       ┌──────────
       │    ◀─────

CREATE & DESTROY:
    │  <<create>>    ┌─────────┐
    │───────────────▶│ :Object │
    │                └────┬────┘
    │                     │
    │     <<destroy>>     │
    │─────────────────────X


FRAGMENTS:
┌──────────────────────────────┐
│ opt [condition]              │  Optional
├──────────────────────────────┤
│                              │
└──────────────────────────────┘

┌──────────────────────────────┐
│ alt [condition1]             │  Alternative
├──────────────────────────────┤
│                              │
├──────────────────────────────┤
│ [else]                       │
│                              │
└──────────────────────────────┘

┌──────────────────────────────┐
│ loop [condition]             │  Loop
├──────────────────────────────┤
│                              │
└──────────────────────────────┘
```

### 6.1.3 Ví dụ: User Login Sequence

```
┌──────┐       ┌────────────┐       ┌────────────┐       ┌──────────┐
│:User │       │:Controller │       │:AuthService│       │:UserRepo │
└──┬───┘       └─────┬──────┘       └─────┬──────┘       └────┬─────┘
   │                 │                    │                   │
   │ 1. login(email, │                    │                   │
   │    password)    │                    │                   │
   │────────────────▶│                    │                   │
   │                 │                    │                   │
   │                 │ 2. authenticate    │                   │
   │                 │    (email, pass)   │                   │
   │                 │───────────────────▶│                   │
   │                 │                    │                   │
   │                 │                    │ 3. findByEmail    │
   │                 │                    │    (email)        │
   │                 │                    │──────────────────▶│
   │                 │                    │                   │
   │                 │                    │ 4. User           │
   │                 │                    │◀─ ─ ─ ─ ─ ─ ─ ─ ─ │
   │                 │                    │                   │
   │                 │     ┌──────────────┴───┐               │
   │                 │     │ alt [user found] │               │
   │                 │     ├──────────────────┤               │
   │                 │     │                  │               │
   │                 │     │ 5. validatePass  │               │
   │                 │     │    (password)    │               │
   │                 │     │                  │               │
   │                 │     │   ┌─────────────┐│               │
   │                 │     │   │alt [valid]  ││               │
   │                 │     │   ├─────────────┤│               │
   │                 │     │   │ 6. generate ││               │
   │                 │     │   │    Token()  ││               │
   │                 │     │   ├─────────────┤│               │
   │                 │     │   │ [invalid]   ││               │
   │                 │     │   │ throw       ││               │
   │                 │     │   │ AuthError   ││               │
   │                 │     │   └─────────────┘│               │
   │                 │     ├──────────────────┤               │
   │                 │     │ [user not found] │               │
   │                 │     │ throw            │               │
   │                 │     │ UserNotFoundError│               │
   │                 │     └──────────────────┘               │
   │                 │                    │                   │
   │                 │ 7. AuthResult      │                   │
   │                 │◀─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                   │
   │                 │                    │                   │
   │ 8. LoginResponse│                    │                   │
   │◀─ ─ ─ ─ ─ ─ ─ ─ │                    │                   │
   │                 │                    │                   │
```

### 6.1.4 Ví dụ: Place Order với nhiều services

```
┌──────┐  ┌──────────┐  ┌─────────────┐  ┌─────────────┐  ┌───────────┐
│:User │  │:OrderCtrl│  │:OrderService│  │:InventorySvc│  │:PaymentSvc│
└──┬───┘  └────┬─────┘  └──────┬──────┘  └──────┬──────┘  └─────┬─────┘
   │           │               │                │               │
   │ placeOrder│               │                │               │
   │──────────▶│               │                │               │
   │           │               │                │               │
   │           │ createOrder   │                │               │
   │           │──────────────▶│                │               │
   │           │               │                │               │
   │           │               │ checkStock     │               │
   │           │               │───────────────▶│               │
   │           │               │                │               │
   │           │               │ StockResult    │               │
   │           │               │◀─ ─ ─ ─ ─ ─ ─ ─│               │
   │           │               │                │               │
   │           │    ┌──────────┴─────────────┐  │               │
   │           │    │ alt [stock available]  │  │               │
   │           │    ├────────────────────────┤  │               │
   │           │    │                        │  │               │
   │           │    │ reserveStock           │  │               │
   │           │    │───────────────────────▶│  │               │
   │           │    │                        │  │               │
   │           │    │ processPayment         │  │               │
   │           │    │───────────────────────────────────────────▶
   │           │    │                        │  │               │
   │           │    │    ┌───────────────────┴──┴──────────┐    │
   │           │    │    │ alt [payment success]           │    │
   │           │    │    ├─────────────────────────────────┤    │
   │           │    │    │ confirmOrder                    │    │
   │           │    │    ├─────────────────────────────────┤    │
   │           │    │    │ [payment failed]                │    │
   │           │    │    │ releaseStock                    │    │
   │           │    │    │ return PaymentError             │    │
   │           │    │    └─────────────────────────────────┘    │
   │           │    │                        │  │               │
   │           │    ├────────────────────────┤  │               │
   │           │    │ [no stock]             │  │               │
   │           │    │ return OutOfStockError │  │               │
   │           │    └────────────────────────┘  │               │
   │           │               │                │               │
   │           │ OrderResult   │                │               │
   │           │◀─ ─ ─ ─ ─ ─ ─ │                │               │
   │           │               │                │               │
   │ Response  │               │                │               │
   │◀─ ─ ─ ─ ─ │               │                │               │
   │           │               │                │               │
```

---

## 6.2 Activity Diagram

Activity Diagram mô tả workflow hoặc business process.

### 6.2.1 Notation

```
Start:          ●

End:            ◉ (hoặc ⊙)

Action:         ┌─────────────────┐
                │    Action       │
                └─────────────────┘

Decision:           ◇
                   / \
           [yes] /   \ [no]
                ▼     ▼

Fork (parallel):    ═══════
                   /       \
                  ▼         ▼

Join:              ▼         ▼
                   \       /
                    ═══════

Swimlane:     │  Customer  │   System   │  Admin   │
              │            │            │          │
              │            │            │          │
```

### 6.2.2 Ví dụ: Order Processing Workflow

```
              │   Customer   │      System       │     Warehouse     │
              │              │                   │                   │
              │      ●       │                   │                   │
              │      │       │                   │                   │
              │      ▼       │                   │                   │
              │ ┌──────────┐ │                   │                   │
              │ │ Browse   │ │                   │                   │
              │ │ Products │ │                   │                   │
              │ └────┬─────┘ │                   │                   │
              │      │       │                   │                   │
              │      ▼       │                   │                   │
              │ ┌──────────┐ │                   │                   │
              │ │ Add to   │ │                   │                   │
              │ │ Cart     │ │                   │                   │
              │ └────┬─────┘ │                   │                   │
              │      │       │                   │                   │
              │      ▼       │                   │                   │
              │      ◇       │                   │                   │
              │     /│\      │                   │                   │
              │    / │ \     │                   │                   │
              │[more]│[done] │                   │                   │
              │   │  │  │    │                   │                   │
              │   │  ▼  │    │                   │                   │
              │   │ ┌───┴────┐                   │                   │
              │   │ │Checkout│                   │                   │
              │   │ └───┬────┘                   │                   │
              │   │     │────────────────────────┼───────────────────│
              │   │     │    │                   │                   │
              │   │     │    ▼                   │                   │
              │   │     │ ┌────────────┐         │                   │
              │   │     │ │ Validate   │         │                   │
              │   │     │ │ Order      │         │                   │
              │   │     │ └─────┬──────┘         │                   │
              │   │     │       │                │                   │
              │   │     │       ◇                │                   │
              │   │     │      / \               │                   │
              │   │     │[valid] [invalid]       │                   │
              │   │     │    │       │           │                   │
              │   │     │    ▼       │           │                   │
              │   │     │ ┌──────────┴─┐         │                   │
              │   │     │ │ Process    │         │                   │
              │   │     │ │ Payment    │         │                   │
              │   │     │ └─────┬──────┘         │                   │
              │   │     │       │                │                   │
              │   │     │       ◇                │                   │
              │   │     │      / \               │                   │
              │   │     │[success] [failed]      │                   │
              │   │     │    │        │          │                   │
              │   │     │    │        ▼          │                   │
              │   │     │    │   ┌─────────┐     │                   │
              │   │     │    │   │ Notify  │     │                   │
              │   │     │    │   │ Error   │     │                   │
              │   │     │    │   └────┬────┘     │                   │
              │   │     │    │        │          │                   │
              │   │     │    │        ▼          │                   │
              │◀──┴─────┴────│────────◉          │                   │
              │              │                   │                   │
              │              │    │              │                   │
              │              │    ▼              │                   │
              │              │ ═══════           │                   │
              │              │  │   │────────────┼──────────────────▶│
              │              │  │   │            │                   │
              │              │  ▼   │            │       ┌──────────┐│
              │         ┌────┴──┐   │            │       │  Pick    ││
              │         │ Send  │   │            │       │  Items   ││
              │         │Confirm│   │            │       └────┬─────┘│
              │         │ Email │   │            │            │      │
              │         └───┬───┘   │            │            ▼      │
              │             │       │            │       ┌──────────┐│
              │◀────────────│       │            │       │  Pack    ││
              │             │       │            │       │  Order   ││
              │             │       │            │       └────┬─────┘│
              │             │       │            │            │      │
              │             │       │            │◀───────────│      │
              │             │       │            │            │      │
              │             │       │            │            ▼      │
              │             │       │            │       ┌──────────┐│
              │             │       │            │       │  Ship    ││
              │             │       │            │       │  Order   ││
              │             │       │            │       └────┬─────┘│
              │             │       │            │            │      │
              │             │       │◀───────────┼────────────│      │
              │             │       │            │            │      │
              │             │       ▼            │            │      │
              │             │  ═══════           │            │      │
              │             │      │             │            │      │
              │             │      ▼             │            │      │
              │             │      ◉             │            │      │
              │              │                   │                   │
```

### 6.2.3 Ví dụ đơn giản: User Registration

```
                    ●
                    │
                    ▼
            ┌──────────────┐
            │ Fill Form    │
            └──────┬───────┘
                   │
                   ▼
            ┌──────────────┐
            │ Submit       │
            └──────┬───────┘
                   │
                   ▼
            ┌──────────────┐
            │ Validate     │
            │ Input        │
            └──────┬───────┘
                   │
                   ◇
                  / \
         [valid]/   \[invalid]
               │     │
               ▼     ▼
        ┌──────────┐ ┌──────────┐
        │ Check    │ │ Show     │
        │ Email    │ │ Errors   │
        │ Exists   │ └────┬─────┘
        └────┬─────┘      │
             │            │
             ◇            │
            / \           │
    [new]  /   \ [exists] │
          │     │         │
          ▼     ▼         │
   ┌──────────┐ ┌─────────┴┐
   │ Create   │ │ Show     │
   │ Account  │ │ Error    │
   └────┬─────┘ └─────┬────┘
        │             │
        ▼             │
   ┌──────────┐       │
   │ Send     │       │
   │ Welcome  │       │
   │ Email    │       │
   └────┬─────┘       │
        │             │
        ▼             ▼
        ◉            ◉
```

---

## 6.3 State Machine Diagram

State Machine Diagram mô tả các trạng thái của một object và transitions giữa chúng.

### 6.3.1 Notation

```
State:
┌─────────────────────────┐
│       StateName         │
├─────────────────────────┤
│ entry / action          │  ← Executed when entering
│ do / activity           │  ← Ongoing activity
│ exit / action           │  ← Executed when exiting
└─────────────────────────┘

Transition:
          event [guard] / action
State1 ───────────────────────────────▶ State2

Initial State:  ●

Final State:    ◉

Choice/Decision: ◇
```

### 6.3.2 Ví dụ: Order State Machine

```
                                    ●
                                    │
                                    │ createOrder()
                                    ▼
                         ┌─────────────────────┐
                         │      PENDING        │
                         ├─────────────────────┤
                         │ entry / notifyUser  │
                         └──────────┬──────────┘
                                    │
                   ┌────────────────┼────────────────┐
                   │                │                │
                   │ pay()          │ cancel()       │ expire() [>24h]
                   │                │                │
                   ▼                ▼                ▼
        ┌─────────────────┐  ┌───────────┐  ┌───────────────┐
        │   PROCESSING    │  │ CANCELLED │  │    EXPIRED    │
        ├─────────────────┤  ├───────────┤  ├───────────────┤
        │entry/chargeCust │  │entry/     │  │entry/         │
        │do/processPayment│  │ refundIfAny│  │ releaseStock │
        └────────┬────────┘  └─────┬─────┘  └───────┬───────┘
                 │                 │                │
                 │                 ▼                ▼
                 │                 ◉                ◉
                 │
        ┌────────┴────────┐
        │                 │
        │paySuccess()     │payFailed()
        │                 │
        ▼                 ▼
┌───────────────┐  ┌───────────────┐
│   CONFIRMED   │  │    FAILED     │
├───────────────┤  ├───────────────┤
│entry/sendConf │  │entry/notifyErr│
│      Email    │  │               │
└───────┬───────┘  └───────┬───────┘
        │                  │
        │ ship()           ▼
        │                  ◉
        ▼
┌───────────────┐
│    SHIPPED    │
├───────────────┤
│entry/sendTrack│
│      ingInfo  │
└───────┬───────┘
        │
        │ deliver()
        ▼
┌───────────────┐
│   DELIVERED   │
├───────────────┤
│entry/request  │
│     Feedback  │
└───────┬───────┘
        │
        │ [after 30 days]
        ▼
        ◉
```

### 6.3.3 C# Implementation với State Pattern

```csharp
// State interface
public interface IOrderState
{
    void Pay(Order order);
    void Cancel(Order order);
    void Ship(Order order);
    void Deliver(Order order);
}

// Context
public class Order
{
    private IOrderState _state;
    
    public Order()
    {
        _state = new PendingState();
    }
    
    public void SetState(IOrderState state)
    {
        _state = state;
        Console.WriteLine($"Order state changed to: {state.GetType().Name}");
    }
    
    public void Pay() => _state.Pay(this);
    public void Cancel() => _state.Cancel(this);
    public void Ship() => _state.Ship(this);
    public void Deliver() => _state.Deliver(this);
}

// Concrete States
public class PendingState : IOrderState
{
    public void Pay(Order order)
    {
        Console.WriteLine("Processing payment...");
        order.SetState(new ProcessingState());
    }
    
    public void Cancel(Order order)
    {
        Console.WriteLine("Order cancelled.");
        order.SetState(new CancelledState());
    }
    
    public void Ship(Order order) => 
        throw new InvalidOperationException("Cannot ship pending order");
        
    public void Deliver(Order order) => 
        throw new InvalidOperationException("Cannot deliver pending order");
}

public class ProcessingState : IOrderState
{
    public void Pay(Order order) => 
        throw new InvalidOperationException("Already processing payment");
        
    public void Cancel(Order order)
    {
        Console.WriteLine("Cancelling and refunding...");
        order.SetState(new CancelledState());
    }
    
    public void Ship(Order order) => 
        throw new InvalidOperationException("Wait for payment confirmation");
        
    public void Deliver(Order order) => 
        throw new InvalidOperationException("Not shipped yet");
}

// ... more states
```

---

## 6.4 Use Case Diagram

Use Case Diagram mô tả chức năng hệ thống từ góc nhìn người dùng.

### 6.4.1 Notation

```
Actor:
   O
  /|\  hoặc  ┌───────┐
  / \        │ Actor │
             └───────┘

Use Case:
    ╭────────────────╮
    │   Use Case     │
    ╰────────────────╯

System Boundary:
┌─────────────────────────────────┐
│         System Name             │
│                                 │
│    ╭─────────╮   ╭─────────╮    │
│    │  UC1    │   │  UC2    │    │
│    ╰─────────╯   ╰─────────╯    │
│                                 │
└─────────────────────────────────┘

Relationships:
───────────────────  Association (Actor to Use Case)
- - - - - - - - - ▶ Include (<<include>>)
- - - - - - - - - ▶ Extend (<<extend>>)
─────────────────▷  Generalization (inheritance)
```

### 6.4.2 Ví dụ: E-Commerce System

```
                           ┌──────────────────────────────────────────────────────────────┐
                           │                    E-Commerce System                          │
                           │                                                              │
   O                       │    ╭──────────────────╮                                      │
  /|\  Customer            │    │  Browse Products │                                      │
  / \  ─────────────────────────│                  │                                      │
        │                  │    ╰──────────────────╯                                      │
        │                  │             │                                                │
        │                  │             │ <<include>>                                    │
        │                  │             ▼                                                │
        │                  │    ╭──────────────────╮                                      │
        ├──────────────────────│  Search Products  │                                      │
        │                  │    ╰──────────────────╯                                      │
        │                  │                                                              │
        │                  │    ╭──────────────────╮                                      │
        ├──────────────────────│  View Product     │                                      │
        │                  │    │  Details         │                                      │
        │                  │    ╰──────────────────╯                                      │
        │                  │             │                                                │
        │                  │             │ <<extend>>                                     │
        │                  │             ▼                                                │
        │                  │    ╭──────────────────╮                                      │
        │                  │    │  View Reviews    │                                      │
        │                  │    ╰──────────────────╯                                      │
        │                  │                                                              │
        │                  │    ╭──────────────────╮                                      │
        ├──────────────────────│  Add to Cart      │                                      │
        │                  │    ╰──────────────────╯                                      │
        │                  │                                                              │
        │                  │    ╭──────────────────╮      ╭──────────────────╮            │
        ├──────────────────────│  Checkout         │─────▶│  Make Payment    │────────────┼──  O
        │                  │    ╰──────────────────╯      ╰──────────────────╯            │   /|\ Payment
        │                  │             │                         │                      │   / \ Gateway
        │                  │             │ <<include>>             │                      │
        │                  │             ▼                         │                      │
        │                  │    ╭──────────────────╮               │                      │
        │                  │    │  Apply Coupon    │               │                      │
        │                  │    ╰──────────────────╯               │                      │
        │                  │                                       │                      │
        │                  │    ╭──────────────────╮               │                      │
        ├──────────────────────│  Track Order      │               │                      │
        │                  │    ╰──────────────────╯               │                      │
        │                  │                                       │                      │
        │                  │    ╭──────────────────╮               │                      │
        └──────────────────────│  Write Review     │               │                      │
                           │    ╰──────────────────╯               │                      │
                           │             △                         │                      │
                           │             │                         │                      │
   O                       │    ╭────────┴─────────╮               │                      │
  /|\  Admin               │    │  Moderate Review │               │                      │
  / \  ────────────────────────│                   │               │                      │
        │                  │    ╰──────────────────╯               │                      │
        │                  │                                       │                      │
        │                  │    ╭──────────────────╮               │                      │
        ├──────────────────────│  Manage Products  │               │                      │
        │                  │    ╰──────────────────╯               │                      │
        │                  │                                       │                      │
        │                  │    ╭──────────────────╮               │                      │
        ├──────────────────────│  Manage Orders    │               │                      │
        │                  │    ╰──────────────────╯               │                      │
        │                  │                                       │                      │
        │                  │    ╭──────────────────╮               │                      │
        └──────────────────────│  View Reports     │               │                      │
                           │    ╰──────────────────╯               │                      │
                           │                                       │                      │
                           └──────────────────────────────────────────────────────────────┘
```

### 6.4.3 Include vs Extend

```
INCLUDE: Base use case ALWAYS calls included use case
─────────────────────────────────────────────────────
    ╭────────────╮     <<include>>      ╭────────────╮
    │  Checkout  │─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─▶│ Validate   │
    ╰────────────╯                      │ Address    │
                                        ╰────────────╯
"Checkout ALWAYS includes Validate Address"


EXTEND: Extended use case MAY call extension use case
─────────────────────────────────────────────────────
    ╭────────────╮     <<extend>>       ╭────────────╮
    │  Checkout  │◀─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│ Apply      │
    ╰────────────╯  [has coupon]        │ Coupon     │
                                        ╰────────────╯
"Checkout MAY BE extended by Apply Coupon (if customer has coupon)"

Note: Arrow direction is OPPOSITE!
- Include: base ──▶ included
- Extend:  base ◀── extension
```

---

## 6.5 Communication Diagram

Communication Diagram (trước đây gọi là Collaboration Diagram) giống Sequence Diagram nhưng focus vào relationships hơn là timeline.

### 6.5.1 Notation

```
┌─────────────┐        1: message()        ┌─────────────┐
│  :Object1   │───────────────────────────▶│  :Object2   │
└─────────────┘                            └─────────────┘
                      2: response()
              ◀ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ 
```

### 6.5.2 Ví dụ: Place Order

```
                              2: validateOrder()
                    ┌─────────────────────────────────┐
                    │                                 │
                    ▼                                 │
           ┌─────────────────┐                        │
           │  :OrderService  │                        │
           └────────┬────────┘                        │
                    │                                 │
     1: placeOrder()│                                 │
                    │        3: checkStock()          │
  ┌─────────────┐   │   ┌────────────────────────▶ ┌──┴───────────┐
  │   :Client   │───┘   │                          │:InventorySvc │
  └─────────────┘       │                          └──────────────┘
                        │
                        │        4: processPayment()
                        │   ┌────────────────────────▶ ┌──────────────┐
                        │   │                          │ :PaymentSvc  │
                        │   │                          └──────────────┘
                        │   │
                        │   │    5: createOrder()
                        │   │   ┌────────────────────▶ ┌──────────────┐
                        └───┴───┘                      │ :OrderRepo   │
                                                       └──────────────┘
```

---

## 6.6 Câu hỏi ôn tập

1. Sequence Diagram và Communication Diagram khác nhau như thế nào?
2. Khi nào dùng Activity Diagram thay vì Flowchart?
3. State Machine Diagram phù hợp với loại objects nào?
4. Phân biệt <<include>> và <<extend>> trong Use Case Diagram?
5. Làm thế nào để chọn đúng loại behavioral diagram cho một scenario?

## 6.7 Bài tập thực hành

### Bài 1: Sequence Diagram
Vẽ Sequence Diagram cho process "Withdraw Money from ATM" với các bước:
- Insert card → Enter PIN → Validate → Select amount → Dispense cash → Return card

### Bài 2: Activity Diagram
Vẽ Activity Diagram cho process "Online Food Ordering" với:
- Browse menu, add to cart, checkout, payment, order confirmation, delivery

### Bài 3: State Machine Diagram
Vẽ State Machine cho "Document Approval Process" với states:
- Draft, Submitted, Under Review, Approved, Rejected, Archived

### Bài 4: Use Case Diagram
Vẽ Use Case Diagram cho "Library Management System" với actors:
- Librarian, Member, System Admin

---
**Tiếp theo**: [Chương 7: Use Case Modeling](../03-use-cases/01-use-case-modeling.md)
