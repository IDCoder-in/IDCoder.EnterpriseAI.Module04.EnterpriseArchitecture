# Lab 16 – Implementing Idempotency in Distributed Applications

## 1. Context

A client can retry `POST /api/orders` after a timeout even though the first request already created `ORD-1001`. Without protection, the retry creates a duplicate.

**Idempotency** means the same request can be repeated without changing the result. The client sends an `Idempotency-Key` header. The API stores the first response for that key and returns it again on retry.

This lab creates `ORD-1001` once, even when the POST is sent twice with the same key.

## 2. Goal

Create a .NET 10 Web API named `OrderIdempotencyApi`.

When the API is running:

- The first POST with key `KEY-1001` creates `ORD-1001` and returns HTTP 201.
- The second POST with the same key returns the same order and does not create a second record.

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
mkdir C:\LearnPath\Module04\Lab16
cd C:\LearnPath\Module04\Lab16
dotnet new webapi -n OrderIdempotencyApi -f net10.0 --use-controllers
cd OrderIdempotencyApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderIdempotencyApi.http
```

### Step 2 – Create the model and controller

Create `Models\OrderModels.cs`:

```csharp
namespace OrderIdempotencyApi.Models;

public sealed class Order
{
    public string OrderId { get; set; } = string.Empty;
    public string CustomerName { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public decimal Total { get; set; }
}

public sealed record CreateOrderRequest(string OrderId, string CustomerName, decimal Total);
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderIdempotencyApi.Models;

namespace OrderIdempotencyApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private static readonly Dictionary<string, Order> Orders = [];
    private static readonly Dictionary<string, Order> IdempotencyStore = [];

    [HttpGet]
    public ActionResult<IEnumerable<Order>> GetAll() => Ok(Orders.Values);

    [HttpPost]
    public ActionResult<Order> Create(CreateOrderRequest request)
    {
        if (!Request.Headers.TryGetValue("Idempotency-Key", out var keyValues) || string.IsNullOrWhiteSpace(keyValues))
        {
            return BadRequest(new { message = "Idempotency-Key is required." });
        }

        string key = keyValues.ToString();
        if (IdempotencyStore.TryGetValue(key, out Order? existing))
        {
            return Ok(existing);
        }

        Order order = new()
        {
            OrderId = request.OrderId,
            CustomerName = request.CustomerName,
            Status = "Received",
            Total = request.Total
        };
        Orders[order.OrderId] = order;
        IdempotencyStore[key] = order;
        return Created($"/api/orders/{order.OrderId}", order);
    }
}
```

Replace `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run --urls http://localhost:5216
```

In a second terminal:

```powershell
@'
{"orderId":"ORD-1001","customerName":"Northwind Retail","total":32.08}
'@ | Set-Content -Encoding ascii .\create-order.json
curl.exe -i -X POST http://localhost:5216/api/orders -H "Content-Type: application/json" -H "Idempotency-Key: KEY-1001" --data-binary "@create-order.json"
curl.exe -i -X POST http://localhost:5216/api/orders -H "Content-Type: application/json" -H "Idempotency-Key: KEY-1001" --data-binary "@create-order.json"
curl.exe -i http://localhost:5216/api/orders
```

## 6. Expected Output

The first POST returns HTTP 201. The second POST returns HTTP 200 and the same `ORD-1001` payload. `GET /api/orders` returns one order.

## 7. Verification

1. Confirm the first POST returns 201.
2. Confirm the retry returns the same order.
3. Confirm `GET /api/orders` contains one item.
4. POST with a missing `Idempotency-Key` and confirm the API returns 400.
