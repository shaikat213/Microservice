**ASP.NET Core 8 Microservices Architecture**

A production-ready microservices solution built with ASP.NET Core 8, implementing Clean Architecture, JWT Authentication, Ocelot API Gateway, RabbitMQ event-driven communication, and Entity Framework Core (Code First).

**Architecture Overview**

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/b98dfbc8-bf2a-48bf-8baf-df33031beb5c" />

**Technologies Used**

ASP.NET Core 8

C#

Entity Framework Core (Code First)

SQL Server

JWT Authentication

Ocelot API Gateway

RabbitMQ

AutoMapper

Swagger / OpenAPI

Clean Architecture

Repository & Unit of Work Pattern

**Solution Structure**

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/5a0688b4-14aa-4db8-b1be-28d882b4be8f" />



**Authentication Flow (JWT)**

User logs in via AuthService

AuthService issues JWT Token

Client sends token to API Gateway

Ocelot validates JWT

Request forwarded to downstream services

RabbitMQ Integration

Event-Driven Communication

ProductService

Publishes ProductCreatedEvent

OrderService

Consumes ProductCreatedEvent

Enables eventual consistency

Exchange Type

fanout

**Shared Project**

Implemented as a Class Library

Contains event contracts only

No business logic

Example:

public class ProductCreatedEvent
{
    public int ProductId { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}

**How to Run the Project**
1️⃣ Prerequisites

.NET SDK 8

SQL Server

RabbitMQ

Visual Studio 2022+

2️⃣ Run RabbitMQ

Access Management UI:

http://localhost:15672


Credentials:

username: guest
password: guest

3️⃣ Update Connection Strings

Update appsettings.json in each service:

"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=MicroservicesDb;Trusted_Connection=True;"
}

4️⃣ Apply Migrations

Run for each service:

dotnet ef database update

5️⃣ Start Services (Order Matters)

RabbitMQ

AuthService

ProductService

OrderService

ApiGateway

**Swagger Endpoints**

Service	URL
AuthService	https://localhost:7136/swagger

ProductService	https://localhost:7262/swagger

OrderService	https://localhost:7022/swagger

API Gateway	https://localhost:7179/swagger

**API Gateway Routes**

Endpoint	Method
  /products	GET, POST
  /products/{id}	GET, PUT, DELETE
  /orders	GET, POST
  /orders/{id}	GET

All routes are secured with JWT.

**Key Features**

Clean Architecture (SOLID)

JWT-secured microservices

API Gateway with Ocelot

Event-driven communication using RabbitMQ

Swagger documentation

Repository & Unit of Work pattern

Decoupled services

Production-ready structure

**Future Improvements**

Docker & docker-compose

MassTransit integration

Outbox pattern

Dead Letter Queue (DLQ)

Centralized logging (Serilog + Seq)

Rate limiting & caching

Saga pattern

**Contributing**

Pull requests are welcome.
For major changes, please open an issue first.

**Support**

If you find this project useful, please star the repository ⭐
It helps others discover it.

**License**

This project is licensed under the MIT License.
