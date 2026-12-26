# Lab 07 – Implementing CQRS in ASP.NET Core

## 1. Context

A read that returns `ORD-1001` does not need the same model as a write that creates `ORD-1004`. **CQRS** separates those paths:

- A **query** reads data and does not change it.
- A **command** changes data and does not return a large read model.

The controller stays thin. It sends a query or a command to a handler.

This lab reads `ORD-1001` and creates `ORD-1004` through separate handlers.

## 2. Goal

Create a .NET 10 Web API named `OrderCqrsApi`.

When the API is running:

- `GET /api/orders/ORD-1001` returns total `32.08`.
- `POST /api/orders` creates `ORD-1004`.
- Reads use `GetOrderQueryHandler`. Writes use `CreateOrderCommandHandler`.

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
mkdir C:\LearnPath\Module04\Lab07
cd C:\LearnPath\Module04\Lab07
dotnet new webapi -n OrderCqrsApi -f net10.0 --use-controllers
cd OrderCqrsApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderCqrsApi.http
```

### Step 2 – Create the store, query, and command

Create `Models\OrderModels.cs`:

```csharp
namespace OrderCqrsApi.Models;

public sealed class Order
{
    public string OrderId { get; set; } = string.Empty;
    public string CustomerName { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public decimal Total { get; set; }
}

public sealed record CreateOrderRequest(string OrderId, string CustomerName, decimal Total);
```

Create `Data\OrderStore.cs`:

```csharp
using OrderCqrsApi.Models;

namespace OrderCqrsApi.Data;

public sealed class OrderStore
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

    public void Add(Order order) => _orders[order.OrderId] = order;
}
```

Create `Queries\GetOrderQueryHandler.cs`:

```csharp
using OrderCqrsApi.Data;
using OrderCqrsApi.Models;

namespace OrderCqrsApi.Queries;

public sealed record GetOrderQuery(string OrderId);

public sealed class GetOrderQueryHandler
{
    private readonly OrderStore _store;

    public GetOrderQueryHandler(OrderStore store)
    {
        _store = store;
    }

    public Order? Handle(GetOrderQuery query) => _store.GetById(query.OrderId);
}
```

Create `Commands\CreateOrderCommandHandler.cs`:

```csharp
using OrderCqrsApi.Data;
using OrderCqrsApi.Models;

namespace OrderCqrsApi.Commands;

public sealed record CreateOrderCommand(string OrderId, string CustomerName, decimal Total);

public sealed class CreateOrderCommandHandler
{
    private readonly OrderStore _store;

    public CreateOrderCommandHandler(OrderStore store)
    {
        _store = store;
    }

    public Order Handle(CreateOrderCommand command)
    {
        Order order = new()
        {
            OrderId = command.OrderId,
            CustomerName = command.CustomerName,
            Status = "Received",
            Total = command.Total
        };
        _store.Add(order);
        return order;
    }
}
```

### Step 3 – Create the controller and Program.cs

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderCqrsApi.Commands;
using OrderCqrsApi.Models;
using OrderCqrsApi.Queries;

namespace OrderCqrsApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly GetOrderQueryHandler _queries;
    private readonly CreateOrderCommandHandler _commands;

    public OrdersController(GetOrderQueryHandler queries, CreateOrderCommandHandler commands)
    {
        _queries = queries;
        _commands = commands;
    }

    [HttpGet("{orderId}")]
    public ActionResult<Order> GetById(string orderId)
    {
        Order? order = _queries.Handle(new GetOrderQuery(orderId));
        return order is null ? NotFound() : Ok(order);
    }

    [HttpPost]
    public ActionResult<Order> Create(CreateOrderRequest request)
    {
        Order order = _commands.Handle(new CreateOrderCommand(request.OrderId, request.CustomerName, request.Total));
        return Created($"/api/orders/{order.OrderId}", order);
    }
}
```

Replace `Program.cs`:

```csharp
using OrderCqrsApi.Commands;
using OrderCqrsApi.Data;
using OrderCqrsApi.Queries;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<OrderStore>();
builder.Services.AddSingleton<GetOrderQueryHandler>();
builder.Services.AddSingleton<CreateOrderCommandHandler>();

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
dotnet run --urls http://localhost:5201
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5201/api/orders/ORD-1001
@'
{"orderId":"ORD-1004","customerName":"Northwind Retail","total":18.00}
'@ | Set-Content -Encoding ascii .\create-order.json
curl.exe -i -X POST http://localhost:5201/api/orders -H "Content-Type: application/json" --data-binary "@create-order.json"
curl.exe -i http://localhost:5201/api/orders/ORD-1004
```

## 6. Expected Output

The GET for `ORD-1001` returns total `32.08`. The POST returns HTTP 201. The following GET returns `ORD-1004` with status `Received`.

## 7. Verification

1. Confirm `ORD-1001` returns 200 and total `32.08`.
2. Confirm POST creates `ORD-1004`.
3. Confirm the controller uses the query handler for GET and the command handler for POST.
4. Confirm `GetOrderQueryHandler` does not add orders.
