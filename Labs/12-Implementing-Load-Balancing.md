# Lab 12 – Implementing Load Balancing

## 1. Context

One order service instance can become a bottleneck. **Load balancing** sends each request to one of several identical instances. YARP can do that with two destinations in one cluster and `RoundRobin` as the policy.

Each backend prints its own instance name so you can see the requests alternate.

This lab places a load balancer on port `5209` in front of two order instances on ports `5210` and `5211`.

## 2. Goal

Create `OrderInstanceA`, `OrderInstanceB`, and `OrderLoadBalancer`.

When all three are running, repeated `GET http://localhost:5209/api/orders/ORD-1001` calls must be served by both instances.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the two order instances

```powershell
mkdir C:\LearnPath\Module04\Lab12
cd C:\LearnPath\Module04\Lab12
dotnet new webapi -n OrderInstanceA -f net10.0 --use-controllers
dotnet new webapi -n OrderInstanceB -f net10.0 --use-controllers
```

In `OrderInstanceA`, remove the weather files and create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderInstanceA.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId) =>
        Ok(new { orderId, instance = "A", total = 32.08m });
}
```

Replace `OrderInstanceA\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

In `OrderInstanceB`, remove the weather files and create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;

namespace OrderInstanceB.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    [HttpGet("{orderId}")]
    public IActionResult GetById(string orderId) =>
        Ok(new { orderId, instance = "B", total = 32.08m });
}
```

Replace `OrderInstanceB\Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();
var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 2 – Create the load balancer

```powershell
cd C:\LearnPath\Module04\Lab12
dotnet new web -n OrderLoadBalancer -f net10.0
cd OrderLoadBalancer
dotnet add package Yarp.ReverseProxy --version 2.3.0
```

Replace `appsettings.json`:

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
      }
    },
    "Clusters": {
      "orders": {
        "LoadBalancingPolicy": "RoundRobin",
        "Destinations": {
          "instance-a": {
            "Address": "http://localhost:5210/"
          },
          "instance-b": {
            "Address": "http://localhost:5211/"
          }
        }
      }
    }
  }
}
```

Replace `Program.cs`:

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
dotnet build C:\LearnPath\Module04\Lab12\OrderInstanceA
dotnet build C:\LearnPath\Module04\Lab12\OrderInstanceB
dotnet build C:\LearnPath\Module04\Lab12\OrderLoadBalancer
```

## 5. Execution

Start the three processes:

```powershell
cd C:\LearnPath\Module04\Lab12\OrderInstanceA
dotnet run --urls http://localhost:5210
```

```powershell
cd C:\LearnPath\Module04\Lab12\OrderInstanceB
dotnet run --urls http://localhost:5211
```

```powershell
cd C:\LearnPath\Module04\Lab12\OrderLoadBalancer
dotnet run --urls http://localhost:5209
```

Then send four requests:

```powershell
1..4 | ForEach-Object { curl.exe -s http://localhost:5209/api/orders/ORD-1001; "" }
```

## 6. Expected Output

Each response includes total `32.08`. Across the four calls, both `"instance":"A"` and `"instance":"B"` appear.

## 7. Verification

1. Confirm all four calls return HTTP 200.
2. Confirm both instances receive traffic.
3. Stop instance B and confirm later calls still succeed through instance A.
4. Restart instance B and confirm it receives traffic again.
