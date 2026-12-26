# Module 04 – Enterprise Software Architecture and Design Patterns

This module teaches the design patterns and architectural styles used in enterprise .NET systems. You will apply SOLID, implement classic patterns, structure applications with Clean Architecture, CQRS, and DDD, then move from a modular monolith to messaging, resilience, and distributed tracing.

## Learning objectives

- Apply SOLID principles to an order-management application.
- Implement factory, strategy, adapter, decorator, observer, and mediator patterns.
- Structure a .NET solution with Clean Architecture and DDD fundamentals.
- Implement CQRS in ASP.NET Core.
- Build a modular monolith and split it into services.
- Place an API gateway and load balancer in front of services.
- Communicate with messages and domain events.
- Add retry, circuit breaker, idempotency, saga, and correlation ID patterns.

## Prerequisites

- C#, ASP.NET Core, and data-access experience from Modules 01 to 03, or equivalent.
- Comfort creating class libraries and Web API projects.

## Required software and technology

- .NET 10 SDK
- Git
- Visual Studio 2022, Visual Studio Code, or another C# editor
- Docker Desktop, when a lab runs a broker, gateway, or second service in a container

Each lab names the extra tools it needs.

## Labs

1. [Applying SOLID Principles to an Order Management Application](Labs/01-Applying-SOLID-To-Order-Management.md)
2. [Implementing Factory and Abstract Factory Patterns](Labs/02-Implementing-Factory-And-Abstract-Factory.md)
3. [Implementing Strategy and Adapter Patterns](Labs/03-Implementing-Strategy-And-Adapter.md)
4. [Implementing Decorator and Observer Patterns](Labs/04-Implementing-Decorator-And-Observer.md)
5. [Implementing Clean Architecture in .NET](Labs/05-Implementing-Clean-Architecture.md)
6. [Implementing Domain-Driven Design Fundamentals](Labs/06-Implementing-Domain-Driven-Design-Fundamentals.md)
7. [Implementing CQRS in ASP.NET Core](Labs/07-Implementing-CQRS-In-ASPNETCore.md)
8. [Implementing Mediator Pattern](Labs/08-Implementing-Mediator-Pattern.md)
9. [Building a Modular Monolithic Application](Labs/09-Building-Modular-Monolithic-Application.md)
10. [Breaking a Monolith into Microservices](Labs/10-Breaking-Monolith-Into-Microservices.md)
11. [Implementing API Gateway and Reverse Proxy](Labs/11-Implementing-API-Gateway-And-Reverse-Proxy.md)
12. [Implementing Load Balancing](Labs/12-Implementing-Load-Balancing.md)
13. [Implementing Message-Based Communication](Labs/13-Implementing-Message-Based-Communication.md)
14. [Implementing Event-Driven Architecture](Labs/14-Implementing-Event-Driven-Architecture.md)
15. [Implementing Retry and Circuit Breaker Patterns](Labs/15-Implementing-Retry-And-Circuit-Breaker.md)
16. [Implementing Idempotency in Distributed Applications](Labs/16-Implementing-Idempotency.md)
17. [Implementing Saga Pattern](Labs/17-Implementing-Saga-Pattern.md)
18. [Implementing Correlation ID and Distributed Tracing](Labs/18-Implementing-Correlation-ID-And-Distributed-Tracing.md)

## Recommended learning sequence

Follow the labs in the order listed above. Pattern labs come first so later architecture labs can reuse the same design vocabulary.
