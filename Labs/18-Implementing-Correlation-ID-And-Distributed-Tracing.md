# Lab 18 – Implementing Correlation ID and Distributed Tracing

## 1. Context

When an order request crosses two services, logs from those services are hard to join. A **correlation ID** is a request identifier that every service logs and forwards. If the client does not send one, the first service creates it.

**Distributed tracing** records the same identifier as a trace that follows the HTTP call. ASP.NET Core already creates an `Activity` for each request. This lab uses `X-Correlation-ID` and prints that value in both services.

## 2. Goal

Create `OrderTraceApi` and `InventoryTraceApi`.

When both APIs are running, `GET http://localhost:5220/api/orders/ORD-1001` must:

- Return total `32.08`
- Echo header `X-Correlation-ID`
- Cause both services to log the same correlation ID

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the inventory service

```powershell
mkdir C:\LearnPath\Module04\Lab18
cd C:\LearnPath\Module04\Lab18
dotnet new webapi -n InventoryTraceApi -f net10.0 --use-controllers
cd InventoryTraceApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\InventoryTraceApi.http
```

Create `Controllers\InventoryController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace InventoryTraceApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class InventoryController : ControllerBase
{
    private readonly ILogger<InventoryController> _logger;

    public InventoryController(ILogger<InventoryController> logger)
    {
        _logger = logger;
    }

    [HttpGet("{sku}")]
    public IActionResult Get(string sku)
    {
        string correlationId = Request.Headers["X-Correlation-ID"].ToString();
        _logger.LogInformation("Inventory {Sku} correlation {CorrelationId}", sku, correlationId);
        return Ok(new { sku, available = 10, correlationId });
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

### Step 2 – Create the order service

```powershell
cd C:\LearnPath\Module04\Lab18
dotnet new webapi -n OrderTraceApi -f net10.0 --use-controllers
cd OrderTraceApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderTraceApi.http
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderTraceApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IHttpClientFactory _httpClientFactory;
    private readonly ILogger<OrdersController> _logger;

    public OrdersController(IHttpClientFactory httpClientFactory, ILogger<OrdersController> logger)
    {
        _httpClientFactory = httpClientFactory;
        _logger = logger;
    }

    [HttpGet("{orderId}")]
    public async Task<IActionResult> GetById(string orderId)
    {
        string correlationId = HttpContext.Items["CorrelationId"]!.ToString()!;
        _logger.LogInformation("Order {OrderId} correlation {CorrelationId}", orderId, correlationId);

        HttpClient inventory = _httpClientFactory.CreateClient("inventory");
        using HttpRequestMessage request = new(HttpMethod.Get, "/api/inventory/SKU-TEA");
        request.Headers.Add("X-Correlation-ID", correlationId);
        HttpResponseMessage response = await inventory.SendAsync(request);
        string inventoryPayload = await response.Content.ReadAsStringAsync();

        return Ok(new
        {
            orderId,
            customerName = "Northwind Retail",
            total = 32.08m,
            correlationId,
            inventory = inventoryPayload
        });
    }
}
```

Replace `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddHttpClient("inventory", client =>
{
    client.BaseAddress = new Uri("http://localhost:5221");
});

var app = builder.Build();

app.Use(async (context, next) =>
{
    string correlationId = context.Request.Headers["X-Correlation-ID"].FirstOrDefault()
        ?? Guid.NewGuid().ToString("N");
    context.Items["CorrelationId"] = correlationId;
    context.Response.OnStarting(() =>
    {
        context.Response.Headers["X-Correlation-ID"] = correlationId;
        return Task.CompletedTask;
    });
    await next();
});

app.MapControllers();
app.Run();
```

### Step 3 – Build

```powershell
dotnet build C:\LearnPath\Module04\Lab18\InventoryTraceApi
dotnet build C:\LearnPath\Module04\Lab18\OrderTraceApi
```

## 5. Execution

```powershell
cd C:\LearnPath\Module04\Lab18\InventoryTraceApi
dotnet run --urls http://localhost:5221
```

```powershell
cd C:\LearnPath\Module04\Lab18\OrderTraceApi
dotnet run --urls http://localhost:5220
```

```powershell
curl.exe -i http://localhost:5220/api/orders/ORD-1001 -H "X-Correlation-ID: CORR-1001"
```

## 6. Expected Output

The response includes header `X-Correlation-ID: CORR-1001` and total `32.08`. Both service consoles log `CORR-1001`.

## 7. Verification

1. Confirm the response header matches `CORR-1001`.
2. Confirm both consoles log the same correlation ID.
3. Repeat the call without the header and confirm the order service generates a new ID.
4. Confirm the order service forwards the same ID to inventory.
