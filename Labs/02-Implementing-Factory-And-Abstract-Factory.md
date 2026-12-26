# Lab 02 – Implementing Factory and Abstract Factory Patterns

## 1. Context

Northwind Retail creates fulfillment documents for each order. A warehouse pickup needs a packing slip. A courier delivery needs a shipping label. The calling code should not construct those documents with `new` in several places.

A **factory** creates one product family member from an input such as fulfillment type. An **abstract factory** creates a matching set of products: the document plus the notifier that goes with it.

This lab creates the documents and notifications for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `OrderFactories`.

When the application runs, it must print:

```text
Pickup slip ORD-1001
Pickup notice ORD-1001 ready at WH-NORTH
Courier label ORD-1001
Courier notice ORD-1001 handed to courier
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
mkdir C:\LearnPath\Module04\Lab02
cd C:\LearnPath\Module04\Lab02
dotnet new console -n OrderFactories -f net10.0
cd OrderFactories
```

### Step 2 – Create the products and factories

Create `Fulfillment\FulfillmentTypes.cs`:

```csharp
namespace OrderFactories.Fulfillment;

public interface IFulfillmentDocument
{
    string Render(string orderId);
}

public interface ICustomerNotifier
{
    string Notify(string orderId);
}

public sealed class PickupSlip : IFulfillmentDocument
{
    public string Render(string orderId) => $"Pickup slip {orderId}";
}

public sealed class CourierLabel : IFulfillmentDocument
{
    public string Render(string orderId) => $"Courier label {orderId}";
}

public sealed class PickupNotifier : ICustomerNotifier
{
    public string Notify(string orderId) => $"Pickup notice {orderId} ready at WH-NORTH";
}

public sealed class CourierNotifier : ICustomerNotifier
{
    public string Notify(string orderId) => $"Courier notice {orderId} handed to courier";
}

public interface IFulfillmentFactory
{
    IFulfillmentDocument CreateDocument();
    ICustomerNotifier CreateNotifier();
}

public sealed class PickupFactory : IFulfillmentFactory
{
    public IFulfillmentDocument CreateDocument() => new PickupSlip();
    public ICustomerNotifier CreateNotifier() => new PickupNotifier();
}

public sealed class CourierFactory : IFulfillmentFactory
{
    public IFulfillmentDocument CreateDocument() => new CourierLabel();
    public ICustomerNotifier CreateNotifier() => new CourierNotifier();
}

public static class FulfillmentFactorySelector
{
    public static IFulfillmentFactory Create(string fulfillmentType) =>
        fulfillmentType switch
        {
            "Pickup" => new PickupFactory(),
            "Courier" => new CourierFactory(),
            _ => throw new ArgumentOutOfRangeException(nameof(fulfillmentType), fulfillmentType, "Unknown fulfillment type.")
        };
}
```

`FulfillmentFactorySelector` is the factory method. `PickupFactory` and `CourierFactory` are abstract-factory implementations: each one creates a matching document and notifier.

### Step 3 – Replace Program.cs

```csharp
using OrderFactories.Fulfillment;

foreach (string fulfillmentType in new[] { "Pickup", "Courier" })
{
    IFulfillmentFactory factory = FulfillmentFactorySelector.Create(fulfillmentType);
    Console.WriteLine(factory.CreateDocument().Render("ORD-1001"));
    Console.WriteLine(factory.CreateNotifier().Notify("ORD-1001"));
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
Pickup slip ORD-1001
Pickup notice ORD-1001 ready at WH-NORTH
Courier label ORD-1001
Courier notice ORD-1001 handed to courier
```

## 7. Verification

1. Confirm pickup and courier each print a matching document and notice.
2. Confirm `Program.cs` never constructs `PickupSlip` or `CourierLabel` directly.
3. Request an unknown fulfillment type and confirm the selector throws.
4. Add a `LockerFactory` without changing the existing pickup or courier factories.
