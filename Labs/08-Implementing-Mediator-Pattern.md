# Lab 08 – Implementing Mediator Pattern

## 1. Context

If every controller constructs its own handler, the HTTP layer knows every use-case type. A **mediator** sits in the middle. The controller sends a request object. The mediator finds the handler and returns the result.

The controller then depends on one abstraction, `IMediator`, instead of a growing list of handlers.

This lab reads `ORD-1001` through a mediator.

## 2. Goal

Create a .NET 10 Web API named `OrderMediatorApi`.

When the API is running:

- `GET /api/orders/ORD-1001` returns total `32.08`.
- The controller sends `GetOrderQuery` through `IMediator`.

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
mkdir C:\LearnPath\Module04\Lab08
cd C:\LearnPath\Module04\Lab08
dotnet new webapi -n OrderMediatorApi -f net10.0 --use-controllers
cd OrderMediatorApi
Remove-Item .\WeatherForecast.cs
Remove-Item .\Controllers\WeatherForecastController.cs
Remove-Item .\OrderMediatorApi.http
```

### Step 2 – Create the mediator, query, and handler

Create `Models\Order.cs`:

```csharp
namespace OrderMediatorApi.Models;

public sealed class Order
{
    public string OrderId { get; set; } = string.Empty;
    public string CustomerName { get; set; } = string.Empty;
    public string Status { get; set; } = string.Empty;
    public decimal Total { get; set; }
}
```

Create `Mediator\MediatorTypes.cs`:

```csharp
using OrderMediatorApi.Models;

namespace OrderMediatorApi.Mediator;

public interface IRequest<TResponse>;

public interface IRequestHandler<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    TResponse Handle(TRequest request);
}

public interface IMediator
{
    TResponse Send<TResponse>(IRequest<TResponse> request);
}

public sealed class Mediator : IMediator
{
    private readonly IServiceProvider _services;

    public Mediator(IServiceProvider services)
    {
        _services = services;
    }

    public TResponse Send<TResponse>(IRequest<TResponse> request)
    {
        Type handlerType = typeof(IRequestHandler<,>).MakeGenericType(request.GetType(), typeof(TResponse));
        object handler = _services.GetRequiredService(handlerType);
        return (TResponse)handlerType.GetMethod("Handle")!.Invoke(handler, [request])!;
    }
}

public sealed record GetOrderQuery(string OrderId) : IRequest<Order?>;

public sealed class GetOrderQueryHandler : IRequestHandler<GetOrderQuery, Order?>
{
    public Order? Handle(GetOrderQuery request) =>
        request.OrderId == "ORD-1001"
            ? new Order
            {
                OrderId = "ORD-1001",
                CustomerName = "Northwind Retail",
                Status = "Completed",
                Total = 32.08m
            }
            : null;
}
```

### Step 3 – Create the controller and Program.cs

Create `Controllers\OrdersController.cs`:

```csharp
using Microsoft.AspNetCore.Mvc;
using OrderMediatorApi.Mediator;
using OrderMediatorApi.Models;

namespace OrderMediatorApi.Controllers;

[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IMediator _mediator;

    public OrdersController(IMediator mediator)
    {
        _mediator = mediator;
    }

    [HttpGet("{orderId}")]
    public ActionResult<Order> GetById(string orderId)
    {
        Order? order = _mediator.Send(new GetOrderQuery(orderId));
        return order is null ? NotFound() : Ok(order);
    }
}
```

Replace `Program.cs`:

```csharp
using OrderMediatorApi.Mediator;
using OrderMediatorApi.Models;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddSingleton<IMediator, Mediator>();
builder.Services.AddSingleton<IRequestHandler<GetOrderQuery, Order?>, GetOrderQueryHandler>();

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
dotnet run --urls http://localhost:5202
```

In a second terminal:

```powershell
curl.exe -i http://localhost:5202/api/orders/ORD-1001
curl.exe -i http://localhost:5202/api/orders/ORD-9999
```

## 6. Expected Output

The first request returns HTTP 200 and total `32.08`. The second request returns HTTP 404.

## 7. Verification

1. Confirm `ORD-1001` returns 200 and total `32.08`.
2. Confirm `ORD-9999` returns 404.
3. Confirm `OrdersController` depends on `IMediator` and does not construct `GetOrderQueryHandler`.
4. Confirm the handler is registered against `IRequestHandler<GetOrderQuery, Order?>`.
