# MyShop

**Microservices-based e-commerce application — distributed systems case study**

[English](README.en.md) · [Türkçe](README.md)

`C#` · `.NET 6 (existing platform)` · `ASP.NET Core` · `Ocelot` · `IdentityServer4` · `JWT` · `MongoDB` · `Redis` · `SQL Server` · `EF Core` · `Dapper` · `CQRS` · `MediatR` · `AutoMapper`

MyShop separates e-commerce business areas into individual API projects. Catalog, basket, ordering, cargo, discounts and comments are organized alongside centralized authentication, an API gateway and an MVC frontend. Payment and Images currently contain starter scaffolds.

> **Project status:** Existing development and architecture case study. End-to-end operation, scalability under load, container orchestration and production security have not been validated. Modernization of .NET 6 and IdentityServer4 is planned. Do not deploy directly to production.

## Contents

- [Project scope](#project-scope)
- [Architecture](#architecture)
- [Services and persistence](#services-and-persistence)
- [API gateway and example endpoints](#api-gateway-and-example-endpoints)
- [Authentication](#authentication)
- [CQRS and MediatR](#cqrs-and-mediatr)
- [Project structure](#project-structure)
- [Local setup](#local-setup)
- [Modernization roadmap](#modernization-roadmap)

## Project scope

| 8 | 6 | 2 | 1 | 1 |
| --- | --- | --- | --- | --- |
| Service projects | Business-area APIs | Starter scaffolds | API gateway | Identity server |

- Catalog: products, categories, brands, product details, product images, offers and content management.
- Basket: user-specific basket retrieval, saving and deletion.
- Order: command/query structures for addresses, orders and order details.
- Cargo: layered features for companies, customers, details and operations.
- Discount: coupon CRUD operations.
- Comment: product reviews and product-specific comment queries.
- MVC frontend: controller and service structures for catalog, product listing, shopping cart, authentication and administration screens.
- Payment and Images: separate API projects exist, but actual payment processing and file/image management are not demonstrated yet.

## Architecture

The diagram summarizes the gateway routes, service projects and reviewed data-access structures. It does not establish that all services are operational at runtime.

```mermaid
flowchart TD
    UI[ASP.NET Core MVC WebUI] --> GW[Ocelot API Gateway]
    UI --> ID[IdentityServer4]
    GW -. JWT validation .-> ID
    GW --> CAT[Catalog API]
    GW --> BAS[Basket API]
    GW --> ORD[Order API]
    GW --> CAR[Cargo API]
    GW --> DIS[Discount API]
    GW --> COM[Comment API]
    GW -. configured route .-> PAY[Payment - scaffold]
    GW -. configured route .-> IMG[Images - scaffold]
    CAT --> M[(MongoDB)]
    BAS --> R[(Redis)]
    ORD --> SQL1[(SQL Server)]
    CAR --> SQL2[(SQL Server)]
    DIS --> SQL3[(SQL Server)]
    COM --> SQL4[(SQL Server)]
```

Separate projects and data-access structures provide a basis for examining business-area boundaries. Distributed transactions, event-driven messaging and service discovery are not presented as implemented features.

## Services and persistence

| Service | Business area | Persistence / technical approach | Status |
| --- | --- | --- | --- |
| Catalog | Products, categories, brands, catalog content | MongoDB.Driver, AutoMapper, DTOs | Business-area API |
| Basket | User baskets | Redis, JWT, DTOs | Business-area API |
| Order | Addresses, orders, order details | SQL Server, EF Core, repository, CQRS, MediatR | Business-area API |
| Cargo | Cargo companies, customers, details, operations | SQL Server, EF Core, N-Layer | Business-area API |
| Discount | Discount coupons | SQL Server, Dapper context and EF Core configuration | Business-area API |
| Comment | Product comments | SQL Server, EF Core | Business-area API |
| Payment | Reserved for payments | ASP.NET Core Web API starter scaffold | Planned |
| Images | Reserved for image management | ASP.NET Core Web API starter scaffold | Planned |

Technology mappings are derived from selected `Program.cs`, context and project files. Database isolation, consistency and service independence require separate runtime validation.

## API gateway and example endpoints

The upstream routes in `ApiGateway/MyShop.OcelotGateway/ocelot.json` forward to downstream paths matching `/api/{everything}`. Gateway authentication uses the `OcelotAuthenticationScheme` scheme.

| Gateway path | Downstream HTTP port |
| --- | ---: |
| `/services/catalog/{everything}` | 7070 |
| `/services/discount/{everything}` | 7071 |
| `/services/order/{everything}` | 7072 |
| `/services/cargo/{everything}` | 7073 |
| `/services/basket/{everything}` | 7074 |
| `/services/comment/{everything}` | 7075 |
| `/services/payment/{everything}` | 7076 |
| `/services/images/{everything}` | 7077 |

Gateway: `http://localhost:5000` · IdentityServer: `http://localhost:5001` · MVC HTTP profile: `http://localhost:5118`.

> `PortNumbers.txt` lists 7076 for Images, while the gateway and Images HTTP launch profile use 7077. This document follows 7077. The Payment and Images starter controllers use `/WeatherForecast`; compatibility with the gateway's `/api/...` template still needs attention.

### Selected controller endpoints

These paths are based on the relevant controller route declarations and are not a complete OpenAPI contract. POST/PUT DTO and command bodies are defined in their respective controllers.

| Service | HTTP | Direct API path |
| --- | --- | --- |
| Catalog | GET, POST, PUT, DELETE | `/api/Products`, `/api/Categories` |
| Catalog | GET | `/api/Products/{id}`, `/api/Products/ProductListWithCategory`, `/api/Products/ProductListWithCategoryByCategoryId?id={id}` |
| Basket | GET, POST, DELETE | `/api/Baskets` |
| Discount | GET, POST, PUT, DELETE | `/api/Discounts` |
| Order | GET, POST, PUT, DELETE | `/api/Orderings`, `/api/Addresses` |
| Cargo | GET, POST, PUT, DELETE | `/api/CargoCompanies` |
| Comment | GET, POST, PUT, DELETE | `/api/Comments` |
| Comment | GET | `/api/Comments/CommentListByProductId?id={id}` |
| Identity | GET | `/api/Users/GetUser` |

Example gateway request: `GET http://localhost:5000/services/catalog/Products` (requires a valid token and matching service configuration).

## Authentication

- IdentityServer4 and ASP.NET Core Identity configuration reside in a separate project.
- Reviewed services use JWT bearer validation and the gateway authentication scheme.
- WebUI registers typed HTTP clients via `IHttpClientFactory` and token message handlers. The existing platform includes client credentials and resource owner password handlers.
- Authentication does not establish correct role and resource-ownership authorization for every endpoint. In particular, the `AllowAnonymous` scope on `CommentsController` requires review.
- The resource owner password approach and IdentityServer4 are modernization targets. New applications should favor supported identity infrastructure and appropriate OAuth/OIDC flows.

## CQRS and MediatR

The Order module is divided into Domain, Application, Persistence and Web API projects. `OrderingsController` exposes read and mutation actions through command/query structures. The Order Web API registers repositories and handlers, while the Application project references MediatR.

```csharp
// Order Web API / Program.cs — selected DI registrations from source
builder.Services.AddDbContext<OrderContext>();
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
builder.Services.AddApplicationService(builder.Configuration);
builder.Services.AddScoped<GetAddressQueryHandler>();
builder.Services.AddScoped<CreateAddressCommandHandler>();
```

This is a useful case study for separating read/write responsibilities and organizing application logic outside controllers. Event sourcing or separate read/write databases have not been verified.

## Project structure

```text
MyShop/
├── ApiGateway/MyShop.OcelotGateway/
├── IdentityServer/MyShop.IdentityServer/
├── Frontends/
│   ├── MyShop.DtoLayer/
│   └── MyShop.WebUI/
├── Services/
│   ├── Catalog/MyShop/
│   ├── Basket/MyShop.Basket/
│   ├── Discount/MyShop/
│   ├── Comment/MyShop.Comment/
│   ├── Cargo/
│   │   ├── MyShop.Cargo.Business/
│   │   ├── MyShop.Cargo.DataAccess/
│   │   ├── MyShop.Cargo.Dto/
│   │   ├── MyShop.Cargo.EntityLayer/
│   │   └── MyShop.Cargo.WebApi/
│   ├── Order/
│   │   ├── Core/MyShop.Order.Application/
│   │   ├── Core/MyShop.Order.Domain/
│   │   ├── Infastructure/MyShop.Order.Persistence/
│   │   └── Presentation/MyShop.Order.WebApi/
│   ├── Payment/MyShop.Payment/
│   └── Images/MyShop.Images/
├── PortNumbers.txt
└── MyShop.sln
```

## Local setup

> These instructions are a starting guide derived from the repository structure. The build and end-to-end setup were not tested during this review. The existing .NET 6 platform is out of support; evaluate it only in an isolated local development environment.

### Prerequisites

- .NET 6 SDK/runtime compatible with the existing projects; Visual Studio or .NET CLI.
- Local/test instances of SQL Server, MongoDB and Redis.
- Development-specific connection and OAuth client settings.

```bash
git clone https://github.com/cemreeryilmaz/MyShop.git
cd MyShop
dotnet restore MyShop.sln
dotnet build MyShop.sln
```

### Configuration

1. Adjust Catalog `DatabaseSettings` and Basket `RedisSettings` for your local instances.
2. Review SQL Server service `DbContext` and connection settings; move existing hard-coded connection strings into secure local configuration.
3. Align IdentityServer database, client, scope and secret settings with WebUI `ClientSettings` and `ServiceApiSettings`. Never commit real credentials. Rotate any previously exposed credentials if necessary.
4. Review migration status and provision the required EF Core schemas for each relevant project. Verify MongoDB and Redis connectivity.
5. Align gateway ports, schemes, hosts and token authority configuration with the service launch profiles.

### Suggested startup order

Run each command in a separate terminal. Review each project's `Properties/launchSettings.json` and HTTPS settings as needed. The HTTP URLs below follow the local gateway port plan.

```bash
dotnet run --project IdentityServer/MyShop.IdentityServer --urls http://localhost:5001
dotnet run --project Services/Catalog/MyShop --urls http://localhost:7070
dotnet run --project Services/Discount/MyShop --urls http://localhost:7071
dotnet run --project Services/Order/Presentation/MyShop.Order.WebApi --urls http://localhost:7072
dotnet run --project Services/Cargo/MyShop.Cargo.WebApi --urls http://localhost:7073
dotnet run --project Services/Basket/MyShop.Basket --urls http://localhost:7074
dotnet run --project Services/Comment/MyShop.Comment --urls http://localhost:7075
dotnet run --project ApiGateway/MyShop.OcelotGateway --urls http://localhost:5000
dotnet run --project Frontends/MyShop.WebUI --urls http://localhost:5118
```

Payment (7076) and Images (7077) can be started separately to inspect the starter scaffolds. Validate development Swagger pages, token acquisition and service calls individually. Docker Compose or a one-command setup is not documented yet.

## Modernization roadmap

- [ ] Migrate to a supported current .NET LTS release and update dependencies.
- [ ] Replace IdentityServer4 and legacy token flows with supported, secure alternatives.
- [ ] Scan secrets (including Git history), separate configuration, review endpoint permissions and resource ownership.
- [ ] Align gateway and launch profiles; add automated integration tests.
- [ ] Implement the Payment and Images business features.
- [ ] Add Dockerfiles, Docker Compose, health checks and a startup guide.
- [ ] Add timeouts, retry, circuit breakers, structured logging and distributed tracing.
- [ ] Introduce messaging, idempotency and consistency strategies where appropriate.
- [ ] Add unit/integration tests and a CI pipeline.
- [ ] Capture real application screenshots, smoke tests and performance measurements.

## Screenshots and validation

No dedicated application screenshot set was verified in the repository tree, so this README does not include broken image references. The Social Preview promotional image is not evidence of an operational UI or load testing.

---

**Developer:** [Cemre Eryılmaz](https://github.com/cemreeryilmaz) · [LinkedIn](https://www.linkedin.com/in/cemreeryilmaz/)
