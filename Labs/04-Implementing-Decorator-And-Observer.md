# Lab 04 – Implementing Decorator and Observer Patterns

## 1. Context

Northwind Retail already has an order service that returns `ORD-1001`. Operations wants timing around that call without editing the original service. A **decorator** wraps the service and adds the extra behavior.

When the order status changes to `Packed`, the warehouse dashboard and the customer notifier both need to hear about it. An **observer** lets those listeners subscribe to the order instead of the order calling each listener by name.

This lab decorates the order lookup and publishes a status change for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `OrderDecoratorObserver`.

When the application runs, it must print:

```text
Lookup ORD-1001
ORD-1001 Completed 32.08
Dashboard ORD-1001 Packed
Notifier ORD-1001 Packed
```

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module04\Lab04
cd C:\LearnPath\Module04\Lab04
dotnet new console -n OrderDecoratorObserver -f net10.0
cd OrderDecoratorObserver
```

### Step 2 – Create the decorator and observers

Create `Orders\OrderTypes.cs`:

```csharp
namespace OrderDecoratorObserver.Orders;

public sealed record Order(string OrderId, string Status, decimal Total);

public interface IOrderService
{
    Order GetById(string orderId);
}

public sealed class OrderService : IOrderService
{
    public Order GetById(string orderId) =>
        orderId == "ORD-1001"
            ? new Order("ORD-1001", "Completed", 32.08m)
            : throw new InvalidOperationException($"Order {orderId} was not found.");
}

public sealed class LoggingOrderService : IOrderService
{
    private readonly IOrderService _inner;

    public LoggingOrderService(IOrderService inner)
    {
        _inner = inner;
    }

    public Order GetById(string orderId)
    {
        Console.WriteLine($"Lookup {orderId}");
        return _inner.GetById(orderId);
    }
}

public interface IOrderObserver
{
    void OnStatusChanged(string orderId, string status);
}

public sealed class DashboardObserver : IOrderObserver
{
    public void OnStatusChanged(string orderId, string status) =>
        Console.WriteLine($"Dashboard {orderId} {status}");
}

public sealed class NotifierObserver : IOrderObserver
{
    public void OnStatusChanged(string orderId, string status) =>
        Console.WriteLine($"Notifier {orderId} {status}");
}

public sealed class OrderStatusPublisher
{
    private readonly List<IOrderObserver> _observers = [];

    public void Subscribe(IOrderObserver observer) => _observers.Add(observer);

    public void ChangeStatus(string orderId, string status)
    {
        foreach (IOrderObserver observer in _observers)
        {
            observer.OnStatusChanged(orderId, status);
        }
    }
}
```

### Step 3 – Replace Program.cs

```csharp
using OrderDecoratorObserver.Orders;

IOrderService orders = new LoggingOrderService(new OrderService());
Order order = orders.GetById("ORD-1001");
Console.WriteLine($"{order.OrderId} {order.Status} {order.Total:0.00}");

OrderStatusPublisher publisher = new();
publisher.Subscribe(new DashboardObserver());
publisher.Subscribe(new NotifierObserver());
publisher.ChangeStatus("ORD-1001", "Packed");
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Lookup ORD-1001
ORD-1001 Completed 32.08
Dashboard ORD-1001 Packed
Notifier ORD-1001 Packed
```

## 7. Verification

1. Confirm the decorator prints `Lookup ORD-1001` before the order details.
2. Confirm both observers receive `Packed`.
3. Remove the notifier subscription and confirm only the dashboard prints.
4. Confirm `OrderService` itself does not write log text.
