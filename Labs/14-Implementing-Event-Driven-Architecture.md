# Lab 14 – Implementing Event-Driven Architecture

## 1. Context

A command says "create this order." An **event** says "this order was created." Other services react to the event without the order service calling them.

In an event-driven design, `OrderService` publishes `OrderCreated`. `WarehouseService` consumes that event and records a packing task. The order service does not know the warehouse URL.

This lab publishes `OrderCreated` for `ORD-1001` through RabbitMQ exchange `northwind.events`.

## 2. Goal

Create a .NET 10 console application named `OrderEvents`.

When RabbitMQ is running, the application must print:

```text
Published OrderCreated ORD-1001
Warehouse packed ORD-1001
```

## 3. Prerequisites

- .NET 10 SDK
- RabbitMQ reachable at `localhost:5672`
- PowerShell or another terminal

```powershell
dotnet --version
docker start learnpath-rabbit
```

If RabbitMQ is not running yet:

```powershell
docker run -d --name learnpath-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:3
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module04\Lab14
cd C:\LearnPath\Module04\Lab14
dotnet new console -n OrderEvents -f net10.0
cd OrderEvents
dotnet add package RabbitMQ.Client --version 7.3.1
```

### Step 2 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;
using RabbitMQ.Client;
using RabbitMQ.Client.Events;

const string exchangeName = "northwind.events";
const string queueName = "northwind.warehouse";
OrderCreated orderCreated = new("ORD-1001", "Northwind Retail", 32.08m);

ConnectionFactory factory = new() { HostName = "localhost" };
await using IConnection connection = await factory.CreateConnectionAsync();
await using IChannel channel = await connection.CreateChannelAsync();
await channel.ExchangeDeclareAsync(exchangeName, ExchangeType.Fanout, durable: false, autoDelete: false);
await channel.QueueDeclareAsync(queueName, durable: false, exclusive: false, autoDelete: false);
await channel.QueueBindAsync(queueName, exchangeName, routingKey: string.Empty);

TaskCompletionSource<string> packed = new();
AsyncEventingBasicConsumer consumer = new(channel);
consumer.ReceivedAsync += async (_, args) =>
{
    OrderCreated received = JsonSerializer.Deserialize<OrderCreated>(args.Body.ToArray())!;
    packed.TrySetResult($"Warehouse packed {received.OrderId}");
    await channel.BasicAckAsync(args.DeliveryTag, multiple: false);
};
await channel.BasicConsumeAsync(queueName, autoAck: false, consumer);

byte[] body = Encoding.UTF8.GetBytes(JsonSerializer.Serialize(orderCreated));
await channel.BasicPublishAsync(exchange: exchangeName, routingKey: string.Empty, body: body);
Console.WriteLine($"Published OrderCreated {orderCreated.OrderId}");
Console.WriteLine(await packed.Task.WaitAsync(TimeSpan.FromSeconds(10)));

public sealed record OrderCreated(string OrderId, string CustomerName, decimal Total);
```

The publisher sends an event to the exchange. The warehouse queue is bound to that exchange, so it receives `OrderCreated` without the publisher naming the warehouse.

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Published OrderCreated ORD-1001
Warehouse packed ORD-1001
```

## 7. Verification

1. Confirm the event is published and the warehouse handler prints `Warehouse packed ORD-1001`.
2. Confirm the publisher uses the exchange name, not the warehouse queue name.
3. Add a second queue bound to the same exchange and confirm it can receive the same event.
4. Stop RabbitMQ and rerun. The application must fail to connect.
