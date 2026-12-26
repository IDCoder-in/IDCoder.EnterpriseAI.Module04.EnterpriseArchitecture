# Lab 15 – Implementing Retry and Circuit Breaker Patterns

## 1. Context

Inventory can fail for a moment and then recover. A **retry** repeats the call a few times before the order service gives up.

If inventory stays down, endless retries make the outage worse. A **circuit breaker** opens after repeated failures and fails fast until a trial call succeeds.

`Microsoft.Extensions.Http.Resilience` adds both behaviors to `HttpClient`.

This lab calls a flaky inventory service that fails twice and then returns stock for `SKU-TEA`.

## 2. Goal

Create `FlakyInventoryApi` and `OrderResilienceApi`.

When both APIs are running, `GET http://localhost:5214/api/orders/ORD-1001/stock` must succeed after retries and return available stock `10`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the flaky inventory service

```powershell
mkdir C:\LearnPath\Module04\Lab15
cd C:\LearnPath\Module04\Lab15
dotnet new webapi -n FlakyInventoryApi -f net10.0 --use-controllers
cd FlakyInventoryApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\FlakyInventoryApi.http
```

Create `Controllers\InventoryController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace FlakyInventoryApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class InventoryController : ControllerBase
{
    private static int _attempts;

    [HttpGet("{sku}")]
    public IActionResult Get(string sku)
    {
        int attempt = Interlocked.Increment(ref _attempts);
        Console.WriteLine($"Inventory attempt {attempt}");
        if (attempt < 3)
        {
            return StatusCode(StatusCodes.Status503ServiceUnavailable);
        }

        return Ok(new { sku, available = 10 });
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

### Step 2 – Create the resilient order service

```powershell
cd C:\LearnPath\Module04\Lab15
dotnet new webapi -n OrderResilienceApi -f net10.0 --use-controllers
cd OrderResilienceApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderResilienceApi.http
dotnet add package Microsoft.Extensions.Http.Resilience --version 10.11.1
```

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderResilienceApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IHttpClientFactory _httpClientFactory;

    public OrdersController(IHttpClientFactory httpClientFactory)
    {
        _httpClientFactory = httpClientFactory;
    }

    [HttpGet("{orderId}/stock")]
    public async Task<IActionResult> GetStock(string orderId)
    {
        HttpClient inventory = _httpClientFactory.CreateClient("inventory");
        HttpResponseMessage response = await inventory.GetAsync("/api/inventory/SKU-TEA");
        string payload = await response.Content.ReadAsStringAsync();
        return Content(payload, "application/json");
    }
}
```

Replace `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddHttpClient("inventory", client =>
{
    client.BaseAddress = new Uri("http://localhost:5215");
}).AddStandardResilienceHandler();

var app = builder.Build();
app.MapControllers();
app.Run();
```

`AddStandardResilienceHandler` retries transient failures and opens a circuit breaker after repeated faults.

### Step 3 – Build

```powershell
dotnet build C:\LearnPath\Module04\Lab15\FlakyInventoryApi
dotnet build C:\LearnPath\Module04\Lab15\OrderResilienceApi
```

## 5. Execution

```powershell
cd C:\LearnPath\Module04\Lab15\FlakyInventoryApi
dotnet run --urls http://localhost:5215
```

```powershell
cd C:\LearnPath\Module04\Lab15\OrderResilienceApi
dotnet run --urls http://localhost:5214
```

```powershell
curl.exe -i http://localhost:5214/api/orders/ORD-1001/stock
```

Watch the inventory console. It must print attempts `1`, `2`, and `3`.

## 6. Expected Output

The order API returns HTTP 200 and JSON with `"available":10`. The inventory console shows three attempts.

## 7. Verification

1. Confirm the client call succeeds even though the first two inventory calls return 503.
2. Confirm the inventory console shows three attempts.
3. Restart both services, change inventory to always return 503, and confirm the order call eventually fails.
4. Restore the original flaky behavior.
