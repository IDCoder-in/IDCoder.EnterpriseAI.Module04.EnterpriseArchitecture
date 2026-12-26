# Lab 06 – Implementing Domain-Driven Design Fundamentals

## 1. Context

An order is more than a data row. In **domain-driven design**, the order is an **aggregate**: it owns its lines and protects its own rules. `OrderId` and `Money` are **value objects**. They are equal when their values are equal.

The aggregate rejects a negative quantity and refuses to complete an order that has no lines. Application code asks the aggregate to change; it does not edit fields from the outside.

This lab builds `ORD-1001` as an aggregate and prints total `32.08`.

## 2. Goal

Create a .NET 10 console application named `OrderDomain`.

When the application runs, it must print:

```text
ORD-1001 lines=2 total=32.08 status=Completed
Rejected empty order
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
mkdir C:\LearnPath\Module04\Lab06
cd C:\LearnPath\Module04\Lab06
dotnet new console -n OrderDomain -f net10.0
cd OrderDomain
```

### Step 2 – Create the domain model

Create `Domain\OrderAggregate.cs`:

```csharp
namespace OrderDomain.Domain;

public readonly record struct OrderId(string Value)
{
    public override string ToString() => Value;
}

public readonly record struct Money(decimal Amount)
{
    public static Money operator +(Money left, Money right) => new(left.Amount + right.Amount);
    public static Money operator *(Money money, int quantity) => new(money.Amount * quantity);
}

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public Money UnitPrice { get; }

    public OrderLine(string sku, int quantity, Money unitPrice)
    {
        if (quantity <= 0)
        {
            throw new InvalidOperationException("Quantity must be positive.");
        }

        Sku = sku;
        Quantity = quantity;
        UnitPrice = unitPrice;
    }

    public Money LineTotal => UnitPrice * Quantity;
}

public sealed class Order
{
    private readonly List<OrderLine> _lines = [];

    public OrderId Id { get; }
    public string CustomerName { get; }
    public string Status { get; private set; } = "Received";
    public IReadOnlyList<OrderLine> Lines => _lines;

    public Order(OrderId id, string customerName)
    {
        Id = id;
        CustomerName = customerName;
    }

    public void AddLine(string sku, int quantity, Money unitPrice)
    {
        _lines.Add(new OrderLine(sku, quantity, unitPrice));
    }

    public Money Total => _lines.Aggregate(new Money(0m), (sum, line) => sum + line.LineTotal);

    public void Complete()
    {
        if (_lines.Count == 0)
        {
            throw new InvalidOperationException("Rejected empty order");
        }

        Status = "Completed";
    }
}
```

### Step 3 – Replace Program.cs

```csharp
using OrderDomain.Domain;

Order order = new(new OrderId("ORD-1001"), "Northwind Retail");
order.AddLine("SKU-TEA", 2, new Money(12.50m));
order.AddLine("SKU-MUG", 1, new Money(7.08m));
order.Complete();
Console.WriteLine($"{order.Id} lines={order.Lines.Count} total={order.Total.Amount:0.00} status={order.Status}");

try
{
    Order empty = new(new OrderId("ORD-1002"), "Contoso Cafe");
    empty.Complete();
}
catch (InvalidOperationException ex)
{
    Console.WriteLine(ex.Message);
}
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
ORD-1001 lines=2 total=32.08 status=Completed
Rejected empty order
```

## 7. Verification

1. Confirm `ORD-1001` completes with total `32.08`.
2. Confirm an empty order cannot complete.
3. Try to add a line with quantity `0` and confirm the aggregate rejects it.
4. Confirm `Status` has a private setter and can change only through `Complete`.
