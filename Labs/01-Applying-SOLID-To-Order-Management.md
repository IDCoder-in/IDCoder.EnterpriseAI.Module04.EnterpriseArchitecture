# Lab 01 – Applying SOLID Principles to an Order Management Application

## 1. Context

Northwind Retail processes order `ORD-1001` for customer `Northwind Retail`. The order contains 2 units of `SKU-TEA` at `12.50` and 1 unit of `SKU-MUG` at `7.08`, for a total of `32.08`.

If one class validates the order, prices it, reserves stock, and writes the receipt, every warehouse or tax change rewrites that class. **SOLID** splits those reasons to change:

- **S – Single Responsibility**: validation, pricing, inventory, and receipt writing live in separate types.
- **O – Open/Closed**: a new pricing rule is a new class, not an edit to a growing `if` chain.
- **L – Liskov Substitution**: any `IPricingRule` can replace another without breaking the processor.
- **I – Interface Segregation**: the processor depends on `Reserve`, not on a warehouse interface that also exports reports.
- **D – Dependency Inversion**: `OrderProcessor` depends on abstractions, not on concrete stores.

This lab builds that design and prints a completed receipt for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `SolidOrders`.

When the application runs, it must print:

```text
Validated ORD-1001
Reserved SKU-TEA x2
Reserved SKU-MUG x1
Priced ORD-1001 total 32.08
Completed ORD-1001 | total 32.08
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
mkdir C:\LearnPath\Module04\Lab01
cd C:\LearnPath\Module04\Lab01
dotnet new console -n SolidOrders -f net10.0
cd SolidOrders
```

### Step 2 – Create the contracts and models

Create `Models\OrderModels.cs`:

```csharp
namespace SolidOrders.Models;

public sealed record OrderLine(string Sku, int Quantity, decimal UnitPrice);

public sealed record Order(string OrderId, string CustomerName, IReadOnlyList<OrderLine> Lines);

public sealed record Receipt(string OrderId, decimal Total, string Status);
```

Create `Abstractions\OrderAbstractions.cs`:

```csharp
using SolidOrders.Models;

namespace SolidOrders.Abstractions;

public interface IOrderValidator
{
    void Validate(Order order);
}

public interface IPricingRule
{
    decimal Price(Order order);
}

public interface IInventoryStore
{
    void Reserve(string sku, int quantity);
}

public interface IReceiptWriter
{
    void Write(Receipt receipt);
}
```

### Step 3 – Create the implementations

Create `Services\OrderServices.cs`:

```csharp
using SolidOrders.Abstractions;
using SolidOrders.Models;

namespace SolidOrders.Services;

public sealed class OrderValidator : IOrderValidator
{
    public void Validate(Order order)
    {
        if (string.IsNullOrWhiteSpace(order.OrderId) || order.Lines.Count == 0)
        {
            throw new InvalidOperationException("Order is incomplete.");
        }

        Console.WriteLine($"Validated {order.OrderId}");
    }
}

public sealed class StandardPricingRule : IPricingRule
{
    public decimal Price(Order order) =>
        order.Lines.Sum(line => line.Quantity * line.UnitPrice);
}

public sealed class InMemoryInventoryStore : IInventoryStore
{
    private readonly Dictionary<string, int> _stock = new()
    {
        ["SKU-TEA"] = 10,
        ["SKU-MUG"] = 5
    };

    public void Reserve(string sku, int quantity)
    {
        if (!_stock.TryGetValue(sku, out int available) || available < quantity)
        {
            throw new InvalidOperationException($"Insufficient stock for {sku}.");
        }

        _stock[sku] = available - quantity;
        Console.WriteLine($"Reserved {sku} x{quantity}");
    }
}

public sealed class ConsoleReceiptWriter : IReceiptWriter
{
    public void Write(Receipt receipt)
    {
        Console.WriteLine($"{receipt.Status} {receipt.OrderId} | total {receipt.Total:0.00}");
    }
}

public sealed class OrderProcessor
{
    private readonly IOrderValidator _validator;
    private readonly IPricingRule _pricingRule;
    private readonly IInventoryStore _inventory;
    private readonly IReceiptWriter _receiptWriter;

    public OrderProcessor(
        IOrderValidator validator,
        IPricingRule pricingRule,
        IInventoryStore inventory,
        IReceiptWriter receiptWriter)
    {
        _validator = validator;
        _pricingRule = pricingRule;
        _inventory = inventory;
        _receiptWriter = receiptWriter;
    }

    public Receipt Process(Order order)
    {
        _validator.Validate(order);
        foreach (OrderLine line in order.Lines)
        {
            _inventory.Reserve(line.Sku, line.Quantity);
        }

        decimal total = _pricingRule.Price(order);
        Console.WriteLine($"Priced {order.OrderId} total {total:0.00}");
        Receipt receipt = new(order.OrderId, total, "Completed");
        _receiptWriter.Write(receipt);
        return receipt;
    }
}
```

### Step 4 – Replace Program.cs

```csharp
using SolidOrders.Models;
using SolidOrders.Services;

Order order = new(
    "ORD-1001",
    "Northwind Retail",
    [
        new OrderLine("SKU-TEA", 2, 12.50m),
        new OrderLine("SKU-MUG", 1, 7.08m)
    ]);

OrderProcessor processor = new(
    new OrderValidator(),
    new StandardPricingRule(),
    new InMemoryInventoryStore(),
    new ConsoleReceiptWriter());

processor.Process(order);
```

`OrderProcessor` never constructs its collaborators. That is dependency inversion. `StandardPricingRule` can be replaced by another `IPricingRule` without editing the processor.

### Step 5 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Validated ORD-1001
Reserved SKU-TEA x2
Reserved SKU-MUG x1
Priced ORD-1001 total 32.08
Completed ORD-1001 | total 32.08
```

## 7. Verification

1. Confirm the printed total is `32.08`.
2. Confirm `OrderProcessor` depends only on the four interfaces.
3. Add a `GoldCustomerPricingRule` that subtracts `1.00` and pass it to the processor. The total must become `31.08`. Restore `StandardPricingRule`.
4. Confirm validation, pricing, inventory, and receipt writing remain in separate types.
