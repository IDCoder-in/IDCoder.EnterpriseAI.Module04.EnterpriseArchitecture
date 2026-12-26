# Lab 13 – Implementing Message-Based Communication

## 1. Context

An HTTP call waits for the other service to finish. A **message** lets the order service publish `ORD-1001` and continue. A warehouse worker consumes the message later.

RabbitMQ stores those messages in a queue. The producer and consumer share the queue name, not a URL of the other process.

This lab publishes `ORD-1001` and consumes it from queue `northwind.orders`.

## 2. Goal

Create a .NET 10 console application named `OrderMessaging`.

When RabbitMQ is running, the application must print:

```text
Published ORD-1001
Consumed ORD-1001 Northwind Retail 32.08
```

## 3. Prerequisites

- .NET 10 SDK
- Docker Desktop
- PowerShell or another terminal

```powershell
dotnet --version
docker --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Start RabbitMQ

```powershell
docker run -d --name learnpath-rabbit -p 5672:5672 -p 15672:15672 rabbitmq:3
```

Wait about 15 seconds. If the container already exists, start it with `docker start learnpath-rabbit`.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module04\Lab13
cd C:\LearnPath\Module04\Lab13
dotnet new console -n OrderMessaging -f net10.0
cd OrderMessaging
dotnet add package RabbitMQ.Client --version 7.3.1
```

### Step 3 – Replace Program.cs

```csharp
using System.Text;
using System.Text.Json;
using RabbitMQ.Client;
using RabbitMQ.Client.Events;

const string queueName = "northwind.orders";
OrderMessage message = new("ORD-1001", "Northwind Retail", 32.08m);

ConnectionFactory factory = new() { HostName = "localhost" };
await using IConnection connection = await factory.CreateConnectionAsync();
await using IChannel channel = await connection.CreateChannelAsync();
await channel.QueueDeclareAsync(queueName, durable: false, exclusive: false, autoDelete: false);

byte[] body = Encoding.UTF8.GetBytes(JsonSerializer.Serialize(message));
await channel.BasicPublishAsync(exchange: string.Empty, routingKey: queueName, body: body);
Console.WriteLine($"Published {message.OrderId}");

TaskCompletionSource<OrderMessage> received = new();
AsyncEventingBasicConsumer consumer = new(channel);
consumer.ReceivedAsync += async (_, args) =>
{
    OrderMessage consumed = JsonSerializer.Deserialize<OrderMessage>(args.Body.ToArray())!;
    received.TrySetResult(consumed);
    await channel.BasicAckAsync(args.DeliveryTag, multiple: false);
};

await channel.BasicConsumeAsync(queueName, autoAck: false, consumer);
OrderMessage result = await received.Task.WaitAsync(TimeSpan.FromSeconds(10));
Console.WriteLine($"Consumed {result.OrderId} {result.CustomerName} {result.Total:0.00}");

public sealed record OrderMessage(string OrderId, string CustomerName, decimal Total);
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Published ORD-1001
Consumed ORD-1001 Northwind Retail 32.08
```

## 7. Verification

1. Confirm the application publishes and consumes `ORD-1001`.
2. Confirm the consumed total is `32.08`.
3. Stop RabbitMQ and rerun. The application must fail to connect. Start RabbitMQ again.
4. Confirm the consumer acknowledges the message with `BasicAckAsync`.
