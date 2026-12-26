# Lab 17 – Implementing Saga Pattern

## 1. Context

Creating an order can require two local transactions: reserve inventory, then capture payment. There is no single database transaction across those services. A **saga** runs the steps in order and runs **compensating** actions if a later step fails.

For `ORD-1001`:

1. Reserve `SKU-TEA`.
2. Capture payment of `32.08`.
3. If payment fails, release the reserved stock.

This lab runs a successful saga and a failing saga.

## 2. Goal

Create a .NET 10 console application named `OrderSaga`.

When the application runs, it must print:

```text
Reserved SKU-TEA for ORD-1001
Captured 32.08 for ORD-1001
Saga completed ORD-1001
Reserved SKU-TEA for ORD-1002
Payment failed for ORD-1002
Released SKU-TEA for ORD-1002
Saga compensated ORD-1002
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
mkdir C:\LearnPath\Module04\Lab17
cd C:\LearnPath\Module04\Lab17
dotnet new console -n OrderSaga -f net10.0
cd OrderSaga
```

### Step 2 – Replace Program.cs

```csharp
InventoryService inventory = new();
PaymentService payments = new();
OrderSaga saga = new(inventory, payments);

saga.Execute("ORD-1001", "SKU-TEA", 2, 32.08m, paymentSucceeds: true);
saga.Execute("ORD-1002", "SKU-TEA", 2, 18.00m, paymentSucceeds: false);

public sealed class InventoryService
{
    public void Reserve(string orderId, string sku, int quantity) =>
        Console.WriteLine($"Reserved {sku} for {orderId}");

    public void Release(string orderId, string sku, int quantity) =>
        Console.WriteLine($"Released {sku} for {orderId}");
}

public sealed class PaymentService
{
    public void Capture(string orderId, decimal amount, bool paymentSucceeds)
    {
        if (!paymentSucceeds)
        {
            throw new InvalidOperationException($"Payment failed for {orderId}");
        }

        Console.WriteLine($"Captured {amount:0.00} for {orderId}");
    }
}

public sealed class OrderSaga
{
    private readonly InventoryService _inventory;
    private readonly PaymentService _payments;

    public OrderSaga(InventoryService inventory, PaymentService payments)
    {
        _inventory = inventory;
        _payments = payments;
    }

    public void Execute(string orderId, string sku, int quantity, decimal amount, bool paymentSucceeds)
    {
        _inventory.Reserve(orderId, sku, quantity);
        try
        {
            _payments.Capture(orderId, amount, paymentSucceeds);
            Console.WriteLine($"Saga completed {orderId}");
        }
        catch (InvalidOperationException ex)
        {
            Console.WriteLine(ex.Message);
            _inventory.Release(orderId, sku, quantity);
            Console.WriteLine($"Saga compensated {orderId}");
        }
    }
}
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Reserved SKU-TEA for ORD-1001
Captured 32.08 for ORD-1001
Saga completed ORD-1001
Reserved SKU-TEA for ORD-1002
Payment failed for ORD-1002
Released SKU-TEA for ORD-1002
Saga compensated ORD-1002
```

## 7. Verification

1. Confirm `ORD-1001` completes without a release.
2. Confirm `ORD-1002` releases stock after payment fails.
3. Move the payment call before the reservation and observe that compensation would have nothing to undo. Restore the original order.
4. Confirm compensation runs only after a later step fails.
