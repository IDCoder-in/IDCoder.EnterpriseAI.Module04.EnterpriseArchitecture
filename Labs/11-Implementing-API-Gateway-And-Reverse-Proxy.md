# Lab 11 – Implementing API Gateway and Reverse Proxy

## 1. Context

Clients should not need to know that orders live on port `5207` and inventory lives on port `5208`. An **API gateway** is the single entry point. A **reverse proxy** forwards each request to the matching backend.

YARP is the ASP.NET Core reverse proxy. Routes match a path such as `/api/orders/{**catch-all}` and send the request to a cluster address.

This lab places a gateway on port `5206` in front of the order and inventory services.

## 2. Goal

Create three .NET 10 applications: `OrderBackend`, `InventoryBackend`, and `OrderGateway`.

When all three are running:

- `GET http://localhost:5206/api/orders/ORD-1001` returns total `32.08`.
- `GET http://localhost:5206/api/inventory/SKU-TEA` returns available stock `10`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

This lab is self-contained. Use separate terminals for the three processes.

## 4. Step-by-Step Practice

### Step 1 – Create the backend services

```powershell
mkdir C:\LearnPath\Module04\Lab11
cd C:\LearnPath\Module04\Lab11
dotnet new webapi -n OrderBackend -f net10.0 --use-controllers
dotnet new webapi -n InventoryBackend -f net10.0 --use-controllers
```

In `OrderBackend`, remove the weather files and create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderBackend.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId) =>
        orderId == "ORD-1001"
            ? Ok(new { orderId = "ORD-1001", customerName = "Northwind Retail", status = "Completed", total = 32.08m })
            : NotFound();
}
```

Replace `OrderBackend\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

In `InventoryBackend`, remove the weather files and create `Controllers\InventoryController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace InventoryBackend.Controllers;

[ApiController]
[Route("api/[controller]")]
public class InventoryController : ControllerBase
{
    [HttpGet("{sku}")]
    public IActionResult Get(string sku) =>
        sku == "SKU-TEA"
            ? Ok(new { sku = "SKU-TEA", available = 10 })
            : NotFound();
}
```

Replace `InventoryBackend\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 2 – Create the gateway

```powershell
cd C:\LearnPath\Module04\Lab11
dotnet new web -n OrderGateway -f net10.0
cd OrderGateway
dotnet add package Yarp.ReverseProxy --version 2.3.0
```

Replace `OrderGateway\appsettings.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ReverseProxy": {
    "Routes": {
      "orders": {
        "ClusterId": "orders",
        "Match": {
          "Path": "/api/orders/{**catch-all}"
        }
      },
      "inventory": {
        "ClusterId": "inventory",
        "Match": {
          "Path": "/api/inventory/{**catch-all}"
        }
      }
    },
    "Clusters": {
      "orders": {
        "Destinations": {
          "order-backend": {
            "Address": "http://localhost:5207/"
          }
        }
      },
      "inventory": {
        "Destinations": {
          "inventory-backend": {
            "Address": "http://localhost:5208/"
          }
        }
      }
    }
  }
}
```

Replace `OrderGateway\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();
app.MapReverseProxy();
app.Run();
```

### Step 3 – Build

```powershell
dotnet build C:\LearnPath\Module04\Lab11\OrderBackend
dotnet build C:\LearnPath\Module04\Lab11\InventoryBackend
dotnet build C:\LearnPath\Module04\Lab11\OrderGateway
```

## 5. Execution

Start each process in its own terminal:

```powershell
cd C:\LearnPath\Module04\Lab11\OrderBackend
dotnet run --urls http://localhost:5207
```

```powershell
cd C:\LearnPath\Module04\Lab11\InventoryBackend
dotnet run --urls http://localhost:5208
```

```powershell
cd C:\LearnPath\Module04\Lab11\OrderGateway
dotnet run --urls http://localhost:5206
```

Then call the gateway:

```powershell
curl.exe -i http://localhost:5206/api/orders/ORD-1001
curl.exe -i http://localhost:5206/api/inventory/SKU-TEA
```

## 6. Expected Output

The gateway returns HTTP 200 for both calls. The order payload includes total `32.08`. The inventory payload includes available `10`.

## 7. Verification

1. Confirm both gateway calls succeed.
2. Call `http://localhost:5207/api/orders/ORD-1001` directly and confirm the backend still works.
3. Stop `OrderBackend` and call the gateway order route. The gateway must fail while the inventory route still works.
4. Confirm the client never needs ports `5207` or `5208` for the happy path.
