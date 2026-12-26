# Lab 10 – Breaking a Monolith into Microservices

## 1. Context

A modular monolith still deploys as one process. When inventory and orders need independent scale or release cycles, each module can become a **microservice**: its own process, its own HTTP API, and its own data.

The order service then calls the inventory service over HTTP. Failure in inventory becomes a remote failure, so the order service must handle a non-success response.

This lab runs Orders on port `5204` and Inventory on port `5205`. Creating `ORD-1001` reserves stock through the inventory service.

## 2. Goal

Create two .NET 10 Web APIs: `InventoryService` and `OrderService`.

When both APIs are running:

- `POST http://localhost:5204/api/orders` creates `ORD-1001` with total `32.08`.
- Inventory for `SKU-TEA` drops from `10` to `8`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

This lab is self-contained. Use two terminals for the two services.

## 4. Step-by-Step Practice

### Step 1 – Create the inventory service

```powershell
mkdir C:\LearnPath\Module04\Lab10
cd C:\LearnPath\Module04\Lab10
dotnet new webapi -n InventoryService -f net10.0 --use-controllers
cd InventoryService
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\InventoryService.http
```

Create `Controllers\InventoryController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace InventoryService.Controllers;

[ApiController]
[Route("api/[controller]")]
public class InventoryController : ControllerBase
{
    private static readonly Dictionary<string, int> Stock = new()
    {
        ["SKU-TEA"] = 10,
        ["SKU-MUG"] = 5
    };

    [HttpGet("{sku}")]
    public ActionResult<object> Get(string sku) =>
        Ok(new { sku, available = Stock.GetValueOrDefault(sku) });

    [HttpPost("reserve")]
    public IActionResult Reserve(ReserveRequest request)
    {
        if (!Stock.TryGetValue(request.Sku, out int available) || available < request.Quantity)
        {
            return Conflict(new { message = $"Insufficient stock for {request.Sku}." });
        }

        Stock[request.Sku] = available - request.Quantity;
        return Ok(new { request.Sku, available = Stock[request.Sku] });
    }
}

public sealed record ReserveRequest(string Sku, int Quantity);
```

Replace `InventoryService\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 2 – Create the order service

```powershell
cd C:\LearnPath\Module04\Lab10
dotnet new webapi -n OrderService -f net10.0 --use-controllers
cd OrderService
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderService.http
```

Create `Models\OrderModels.cs`:

```csharp
namespace OrderService.Models;

public sealed record OrderLine(string Sku, int Quantity, decimal UnitPrice);

public sealed class Order
{
    public string OrderId { get; set; } = string.Empty;
    public string CustomerName { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public decimal Total { get; set; }
}

public sealed record CreateOrderRequest(string OrderId, string CustomerName, List<OrderLine> Lines);
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderService.Models;

namespace OrderService.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private static readonly Dictionary<string, Order> Orders = [];
    private readonly IHttpClientFactory _httpClientFactory;

    public OrdersController(IHttpClientFactory httpClientFactory)
    {
        _httpClientFactory = httpClientFactory;
    }

    [HttpGet("{orderId}")]
    public ActionResult<Order> GetById(string orderId) =>
        Orders.TryGetValue(orderId, out Order? order) ? Ok(order) : NotFound();

    [HttpPost]
    public async Task<ActionResult<Order>> Create(CreateOrderRequest request)
    {
        HttpClient inventory = _httpClientFactory.CreateClient("inventory");
        foreach (OrderLine line in request.Lines)
        {
            HttpResponseMessage response = await inventory.PostAsJsonAsync(
                "/api/inventory/reserve",
                new { sku = line.Sku, quantity = line.Quantity });
            if (!response.IsSuccessStatusCode)
            {
                return Conflict(new { message = $"Inventory rejected {line.Sku}." });
            }
        }

        Order order = new()
        {
            OrderId = request.OrderId,
            CustomerName = request.CustomerName,
            Status = "Received",
            Total = request.Lines.Sum(line => line.Quantity * line.UnitPrice)
        };
        Orders[order.OrderId] = order;
        return Created($"/api/orders/{order.OrderId}", order);
    }
}
```

Replace `OrderService\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
builder.Services.AddHttpClient("inventory", client =>
{
    client.BaseAddress = new Uri("http://localhost:5205");
});
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 3 – Build both services

```powershell
dotnet build C:\LearnPath\Module04\Lab10\InventoryService
dotnet build C:\LearnPath\Module04\Lab10\OrderService
```

## 5. Execution

In the first terminal:

```powershell
cd C:\LearnPath\Module04\Lab10\InventoryService
dotnet run --urls http://localhost:5205
```

In the second terminal:

```powershell
cd C:\LearnPath\Module04\Lab10\OrderService
dotnet run --urls http://localhost:5204
```

In a third terminal:

```powershell
@'
{"orderId":"ORD-1001","customerName":"Northwind Retail","lines":[{"sku":"SKU-TEA","quantity":2,"unitPrice":12.50},{"sku":"SKU-MUG","quantity":1,"unitPrice":7.08}]}
'@ | Set-Content -Encoding ascii .\create-order.json
curl.exe -i -X POST http://localhost:5204/api/orders -H "Content-Type: application/json" --data-binary "@create-order.json"
curl.exe -i http://localhost:5204/api/orders/ORD-1001
curl.exe -i http://localhost:5205/api/inventory/SKU-TEA
```

## 6. Expected Output

The POST returns HTTP 201 and total `32.08`. The order GET returns `ORD-1001`. Inventory reports `available` `8` for `SKU-TEA`.

## 7. Verification

1. Confirm both services start on their own ports.
2. Confirm creating `ORD-1001` reserves inventory through HTTP.
3. Stop InventoryService and POST another order. The order service must fail instead of creating the order.
4. Restart InventoryService and confirm a new reservation succeeds.
