# Lab 09 – Building a Modular Monolithic Application

## 1. Context

Northwind Retail can keep one deployable application and still separate business areas. A **modular monolith** hosts several modules in one process. Each module owns its routes and data. Modules talk through a small public contract, not by reaching into each other's internals.

This lab hosts an Orders module and an Inventory module in one API. Creating `ORD-1001` asks Inventory to reserve stock, then stores the order.

## 2. Goal

Create a .NET 10 Web API named `OrderModularApi`.

When the API is running:

- `POST /api/orders` creates `ORD-1001` and reserves inventory.
- `GET /api/orders/ORD-1001` returns total `32.08`.
- `GET /api/inventory/SKU-TEA` shows the remaining stock.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module04\Lab09
cd C:\LearnPath\Module04\Lab09
dotnet new webapi -n OrderModularApi -f net10.0 --use-controllers
cd OrderModularApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderModularApi.http
```

### Step 2 – Create the inventory module

Create `Modules\Inventory\InventoryModule.cs`:

```csharp
namespace OrderModularApi.Modules.Inventory;

public interface IInventoryModule
{
    bool TryReserve(string sku, int quantity);
    int GetAvailable(string sku);
}

public sealed class InventoryModule : IInventoryModule
{
    private readonly Dictionary<string, int> _stock = new()
    {
        ["SKU-TEA"] = 10,
        ["SKU-MUG"] = 5
    };

    public bool TryReserve(string sku, int quantity)
    {
        if (!_stock.TryGetValue(sku, out int available) || available < quantity)
        {
            return false;
        }

        _stock[sku] = available - quantity;
        return true;
    }

    public int GetAvailable(string sku) =>
        _stock.TryGetValue(sku, out int available) ? available : 0;
}
```

Create `Controllers\InventoryController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderModularApi.Modules.Inventory;

namespace OrderModularApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class InventoryController : ControllerBase
{
    private readonly IInventoryModule _inventory;

    public InventoryController(IInventoryModule inventory)
    {
        _inventory = inventory;
    }

    [HttpGet("{sku}")]
    public ActionResult<object> Get(string sku) =>
        Ok(new { sku, available = _inventory.GetAvailable(sku) });
}
```

### Step 3 – Create the orders module

Create `Modules\Orders\OrderModels.cs`:

```csharp
namespace OrderModularApi.Modules.Orders;

public sealed record OrderLine(string Sku, int Quantity, decimal UnitPrice);

public sealed class Order
{
    public string OrderId { get; set; } = string.Empty;
    public string CustomerName { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public decimal Total { get; set; }
    public List<OrderLine> Lines { get; set; } = [];
}

public sealed record CreateOrderRequest(string OrderId, string CustomerName, List<OrderLine> Lines);
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderModularApi.Modules.Inventory;
using OrderModularApi.Modules.Orders;

namespace OrderModularApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private static readonly Dictionary<string, Order> Orders = [];
    private readonly IInventoryModule _inventory;

    public OrdersController(IInventoryModule inventory)
    {
        _inventory = inventory;
    }

    [HttpGet("{orderId}")]
    public ActionResult<Order> GetById(string orderId) =>
        Orders.TryGetValue(orderId, out Order? order) ? Ok(order) : NotFound();

    [HttpPost]
    public ActionResult<Order> Create(CreateOrderRequest request)
    {
        foreach (OrderLine line in request.Lines)
        {
            if (!_inventory.TryReserve(line.Sku, line.Quantity))
            {
                return Conflict(new { message = $"Insufficient stock for {line.Sku}." });
            }
        }

        Order order = new()
        {
            OrderId = request.OrderId,
            CustomerName = request.CustomerName,
            Status = "Received",
            Lines = request.Lines,
            Total = request.Lines.Sum(line => line.Quantity * line.UnitPrice)
        };
        Orders[order.OrderId] = order;
        return Created($"/api/orders/{order.OrderId}", order);
    }
}
```

Replace `Program.cs`:

```csharp
using OrderModularApi.Modules.Inventory;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<IInventoryModule, InventoryModule>();

var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5203
```

In a second terminal:

```powershell
@'
{"orderId":"ORD-1001","customerName":"Northwind Retail","lines":[{"sku":"SKU-TEA","quantity":2,"unitPrice":12.50},{"sku":"SKU-MUG","quantity":1,"unitPrice":7.08}]}
'@ | Set-Content -Encoding ascii .\create-order.json
curl.exe -i -X POST http://localhost:5203/api/orders -H "Content-Type: application/json" --data-binary "@create-order.json"
curl.exe -i http://localhost:5203/api/orders/ORD-1001
curl.exe -i http://localhost:5203/api/inventory/SKU-TEA
```

## 6. Expected Output

The POST returns HTTP 201 and total `32.08`. The order GET returns the same order. The inventory GET returns `available` `8` for `SKU-TEA`.

## 7. Verification

1. Confirm POST creates `ORD-1001` with total `32.08`.
2. Confirm `SKU-TEA` available quantity is `8` after the reservation.
3. Confirm Orders depends on `IInventoryModule`, not on the inventory dictionary.
4. POST the same lines again with a large quantity and confirm the API returns 409.
