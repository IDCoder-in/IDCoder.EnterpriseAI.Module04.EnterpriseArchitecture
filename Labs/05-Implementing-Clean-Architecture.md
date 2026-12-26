# Lab 05 – Implementing Clean Architecture in .NET

## 1. Context

A controller that opens SQL, prices an order, and formats JSON mixes policy with infrastructure. **Clean Architecture** keeps the domain at the center:

- **Domain** holds the order model and has no project references.
- **Application** holds use cases and depends only on Domain.
- **Infrastructure** implements persistence.
- **Api** is the HTTP host. It depends on Application and Infrastructure.

Dependencies point inward. The domain never mentions ASP.NET Core or a database.

This lab returns `ORD-1001` with total `32.08` through that structure.

## 2. Goal

Create a .NET 10 solution named `OrderClean`.

When the API is running:

- `GET /api/orders/ORD-1001` returns HTTP 200 and total `32.08`.
- `GET /api/orders/ORD-9999` returns HTTP 404.
- `OrderClean.Domain` has no references to the other projects.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- `curl.exe` or another HTTP client

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the solution

```powershell
mkdir C:\LearnPath\Module04\Lab05
cd C:\LearnPath\Module04\Lab05
dotnet new sln -n OrderClean
# The .NET 10 SDK creates OrderClean.slnx.
dotnet new classlib -n OrderClean.Domain -f net10.0
dotnet new classlib -n OrderClean.Application -f net10.0
dotnet new classlib -n OrderClean.Infrastructure -f net10.0
dotnet new webapi -n OrderClean.Api -f net10.0 --use-controllers
dotnet sln add OrderClean.Domain OrderClean.Application OrderClean.Infrastructure OrderClean.Api
dotnet add OrderClean.Application reference OrderClean.Domain
dotnet add OrderClean.Infrastructure reference OrderClean.Application
dotnet add OrderClean.Api reference OrderClean.Application
dotnet add OrderClean.Api reference OrderClean.Infrastructure
Remove-Item .\OrderClean.Domain\Class1.cs
Remove-Item .\OrderClean.Application\Class1.cs
Remove-Item .\OrderClean.Infrastructure\Class1.cs
Remove-Item .\OrderClean.Api\WeatherForecast.cs
Remove-Item .\OrderClean.Api\Controllers\WeatherForecastController.cs
Remove-Item .\OrderClean.Api\OrderClean.Api.http
```

### Step 2 – Create the domain and application layers

Create `OrderClean.Domain\Order.cs`:

```csharp
namespace OrderClean.Domain;

public sealed class Order
{
    public string OrderId { get; init; } = string.Empty;
    public string CustomerName { get; init; } = string.Empty;
    public string Status { get; init; } = string.Empty;
    public decimal Total { get; init; }
}
```

Create `OrderClean.Application\IOrderRepository.cs`:

```csharp
using OrderClean.Domain;

namespace OrderClean.Application;

public interface IOrderRepository
{
    Order? GetById(string orderId);
}
```

Create `OrderClean.Application\GetOrderHandler.cs`:

```csharp
using OrderClean.Domain;

namespace OrderClean.Application;

public sealed class GetOrderHandler
{
    private readonly IOrderRepository _orders;

    public GetOrderHandler(IOrderRepository orders)
    {
        _orders = orders;
    }

    public Order? Handle(string orderId) => _orders.GetById(orderId);
}
```

### Step 3 – Create infrastructure and the API

Create `OrderClean.Infrastructure\InMemoryOrderRepository.cs`:

```csharp
using OrderClean.Application;
using OrderClean.Domain;

namespace OrderClean.Infrastructure;

public sealed class InMemoryOrderRepository : IOrderRepository
{
    private readonly Dictionary<string, Order> _orders = new()
    {
        ["ORD-1001"] = new Order
        {
            OrderId = "ORD-1001",
            CustomerName = "Northwind Retail",
            Status = "Completed",
            Total = 32.08m
        }
    };

    public Order? GetById(string orderId) =>
        _orders.TryGetValue(orderId, out Order? order) ? order : null;
}
```

Create `OrderClean.Api\Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderClean.Application;
using OrderClean.Domain;

namespace OrderClean.Api.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly GetOrderHandler _handler;

    public OrdersController(GetOrderHandler handler)
    {
        _handler = handler;
    }

    [HttpGet("{orderId}")]
    public ActionResult<Order> GetById(string orderId)
    {
        Order? order = _handler.Handle(orderId);
        return order is null
            ? NotFound(new { message = $"Order {orderId} was not found." })
            : Ok(order);
    }
}
```

Replace `OrderClean.Api\Program.cs`:

```csharp
using OrderClean.Application;
using OrderClean.Infrastructure;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<IOrderRepository, InMemoryOrderRepository>();
builder.Services.AddSingleton<GetOrderHandler>();

var app = builder.Build();
app.MapControllers();
app.Run();
```

### Step 4 – Build

```powershell
dotnet build OrderClean.slnx
```

## 5. Execution

```powershell
cd OrderClean.Api
dotnet run --urls http://localhost:5200
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5200/api/orders/ORD-1001
curl.exe -i http://localhost:5200/api/orders/ORD-9999
```

## 6. Expected Output

The first request returns HTTP 200 and JSON that includes `"total":32.08`. The second request returns HTTP 404.

## 7. Verification

1. Confirm `ORD-1001` returns 200 and total `32.08`.
2. Confirm `ORD-9999` returns 404.
3. Open `OrderClean.Domain.csproj` and confirm it has no project references.
4. Confirm the controller depends on `GetOrderHandler`, not on `InMemoryOrderRepository`.
