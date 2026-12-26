# Lab 03 – Implementing Strategy and Adapter Patterns

## 1. Context

Northwind Retail prices `ORD-1001` in more than one way. A standard customer pays `32.08`. A gold customer receives a `1.00` discount. The pricing algorithm should be replaceable without rewriting the checkout flow. That is the **strategy** pattern.

The warehouse tax service still returns a legacy payload: `TAX|2.57`. The order application wants a decimal. An **adapter** translates the legacy service into the interface the application already uses.

This lab prices `ORD-1001` with two strategies and reads tax through an adapter.

## 2. Goal

Create a .NET 10 console application named `OrderStrategyAdapter`.

When the application runs, it must print:

```text
Standard total 32.08
Gold total 31.08
Adapted tax 2.57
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
mkdir C:\LearnPath\Module04\Lab03
cd C:\LearnPath\Module04\Lab03
dotnet new console -n OrderStrategyAdapter -f net10.0
cd OrderStrategyAdapter
```

### Step 2 – Create the strategies and adapter

Create `Pricing\PricingTypes.cs`:

```csharp
namespace OrderStrategyAdapter.Pricing;

public interface IPricingStrategy
{
    decimal Calculate(decimal subtotal);
}

public sealed class StandardPricingStrategy : IPricingStrategy
{
    public decimal Calculate(decimal subtotal) => subtotal;
}

public sealed class GoldPricingStrategy : IPricingStrategy
{
    public decimal Calculate(decimal subtotal) => subtotal - 1.00m;
}

public sealed class Checkout
{
    private readonly IPricingStrategy _strategy;

    public Checkout(IPricingStrategy strategy)
    {
        _strategy = strategy;
    }

    public decimal Total(decimal subtotal) => _strategy.Calculate(subtotal);
}

public sealed class LegacyTaxService
{
    public string GetTaxPayload(string orderId) => orderId == "ORD-1001" ? "TAX|2.57" : "TAX|0.00";
}

public interface ITaxCalculator
{
    decimal GetTax(string orderId);
}

public sealed class LegacyTaxAdapter : ITaxCalculator
{
    private readonly LegacyTaxService _legacyTaxService;

    public LegacyTaxAdapter(LegacyTaxService legacyTaxService)
    {
        _legacyTaxService = legacyTaxService;
    }

    public decimal GetTax(string orderId)
    {
        string payload = _legacyTaxService.GetTaxPayload(orderId);
        string[] parts = payload.Split('|');
        return decimal.Parse(parts[1]);
    }
}
```

### Step 3 – Replace Program.cs

```csharp
using OrderStrategyAdapter.Pricing;

decimal subtotal = 32.08m;
Console.WriteLine($"Standard total {new Checkout(new StandardPricingStrategy()).Total(subtotal):0.00}");
Console.WriteLine($"Gold total {new Checkout(new GoldPricingStrategy()).Total(subtotal):0.00}");

ITaxCalculator taxCalculator = new LegacyTaxAdapter(new LegacyTaxService());
Console.WriteLine($"Adapted tax {taxCalculator.GetTax("ORD-1001"):0.00}");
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
Standard total 32.08
Gold total 31.08
Adapted tax 2.57
```

## 7. Verification

1. Confirm the standard total is `32.08` and the gold total is `31.08`.
2. Confirm `Checkout` depends on `IPricingStrategy`, not on a customer-type `if` chain.
3. Confirm `Program.cs` uses `ITaxCalculator` and never parses the legacy payload itself.
4. Change the gold discount to `2.00` and confirm the gold total becomes `30.08`. Restore `1.00`.
