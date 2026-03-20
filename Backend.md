# Backend — Finance Tracker API

## Overview

The backend is an **ASP.NET Core 10 Web API** using **Entity Framework Core 10** with **PostgreSQL 16**. It follows **Clean Architecture** with four separate projects.

## Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Framework | ASP.NET Core | 10.0 |
| ORM | Entity Framework Core (Npgsql) | 10.0 |
| Database | PostgreSQL | 16 (Alpine) |
| API Docs | OpenAPI + Scalar UI | — |
| SDK | .NET SDK | 10.0 (pinned via `global.json`) |
| App Version | — | 0.1.0 |

## Project Structure

```
src/
├── FinanceTracker.Domain/                # Domain Layer
│   ├── Entities/
│   │   ├── Category.cs                   # Category entity
│   │   └── Transaction.cs                # Transaction entity
│   ├── Enums/
│   │   └── TransactionType.cs            # Income, Expense, Investment
│   └── Interfaces/
│       ├── ICategoryRepository.cs        # Repository contract
│       └── ITransactionRepository.cs     # Repository contract
│
├── FinanceTracker.Application/           # Application Layer
│   ├── Dtos/
│   │   ├── CategoryCreateDto.cs          # Request DTO
│   │   ├── CategoryReadDto.cs            # Response DTO
│   │   ├── TransactionCreateDto.cs       # Request DTO
│   │   └── TransactionReadDto.cs         # Response DTO
│   ├── Services/
│   │   ├── ICategoryService.cs           # Service interface
│   │   ├── CategoryService.cs            # Service implementation
│   │   ├── ITransactionService.cs        # Service interface
│   │   └── TransactionService.cs         # Service implementation
│   └── DependencyInjection.cs            # AddApplication() extension
│
├── FinanceTracker.Infrastructure/        # Infrastructure Layer
│   ├── Data/
│   │   ├── AppDbContext.cs               # EF Core DbContext
│   │   └── Configurations/
│   │       ├── CategoryConfiguration.cs  # Fluent API config
│   │       └── TransactionConfiguration.cs
│   ├── Repositories/
│   │   ├── CategoryRepository.cs         # Repository implementation
│   │   └── TransactionRepository.cs      # Repository implementation
│   ├── Migrations/                       # EF Core migrations
│   └── DependencyInjection.cs            # AddInfrastructure() extension
│
├── FinanceTracker.Presentation/          # Presentation Layer
│   ├── Controllers/
│   │   ├── CategoryController.cs         # Category endpoints
│   │   └── TransactionController.cs      # Transaction endpoints
│   ├── Middleware/
│   │   └── ExceptionHandlingMiddleware.cs
│   ├── Program.cs                        # Entry point
│   ├── appsettings.json                  # Configuration
│   ├── Dockerfile                        # Multi-stage build
│   └── FinanceTracker.Presentation.csproj
│
└── FinanceTracker.slnx                   # Solution file
```

## API Endpoints

### Categories

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------------|-------------|----------|
| `GET` | `/api/categories` | Get all categories | — | `CategoryReadDto[]` |
| `GET` | `/api/categories/{id}` | Get category by ID | — | `CategoryReadDto` |
| `POST` | `/api/categories` | Create category | `CategoryCreateDto` | `CategoryReadDto` (201) |
| `PUT` | `/api/categories/{id}` | Update category | `CategoryCreateDto` | `CategoryReadDto` |
| `DELETE` | `/api/categories/{id}` | Delete category | — | 204 No Content |

**Special behaviors:**
- Deleting a category reassigns its transactions to `"Uncategorized"` (Id=1)
- The default category `"Uncategorized"` cannot be deleted or renamed
- Category names must be unique

### Transactions

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------------|-------------|----------|
| `GET` | `/api/transactions` | Get all (newest first) | — | `TransactionReadDto[]` |
| `GET` | `/api/transactions/{id}` | Get by ID | — | `TransactionReadDto` |
| `POST` | `/api/transactions` | Create transaction | `TransactionCreateDto` | `TransactionReadDto` (201) |
| `PUT` | `/api/transactions/{id}` | Update transaction | `TransactionCreateDto` | `TransactionReadDto` |
| `DELETE` | `/api/transactions/{id}` | Delete transaction | — | 204 No Content |

### Health

| Method | Endpoint | Description |
|--------|----------|------------|
| `GET` | `/health` | Health check (used by K8s probes) |

## Domain Entities

### Category

```csharp
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public ICollection<Transaction> Transactions { get; set; }
}
```

### Transaction

```csharp
public class Transaction
{
    public int Id { get; set; }
    public string Title { get; set; }
    public decimal Amount { get; set; }
    public string Description { get; set; }
    public DateTime Date { get; set; }
    public TransactionType Type { get; set; }
    public int CategoryId { get; set; }
    public Category Category { get; set; }
}
```

### TransactionType (Enum)

```csharp
public enum TransactionType
{
    Income = 1,
    Expense = 2,
    Investment = 3
}
```

Serialized as **string** (not integer) via `JsonStringEnumConverter`.

## DTOs

**Request (Create/Update):**
```json
// CategoryCreateDto
{ "name": "Salary" }

// TransactionCreateDto
{
  "title": "Monthly salary",
  "amount": 3500.00,
  "description": "March 2026",
  "date": "2026-03-01T00:00:00Z",
  "type": "Income",
  "categoryId": 2
}
```

**Response (Read):**
```json
// CategoryReadDto
{ "id": 2, "name": "Salary" }

// TransactionReadDto
{
  "id": 1,
  "title": "Monthly salary",
  "amount": 3500.00,
  "description": "March 2026",
  "date": "2026-03-01T00:00:00Z",
  "type": "Income",
  "categoryId": 2
}
```

## Database

### Schema

```sql
-- Categories
CREATE TABLE "Categories" (
    "Id"   INTEGER PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    "Name" TEXT NOT NULL
);
CREATE UNIQUE INDEX "IX_Categories_Name" ON "Categories" ("Name");

-- Transactions
CREATE TABLE "Transactions" (
    "Id"          INTEGER PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    "Title"       TEXT NOT NULL,
    "Amount"      NUMERIC(18,2) NOT NULL,
    "Description" TEXT,
    "Date"        TIMESTAMP WITH TIME ZONE NOT NULL,
    "Type"        TEXT NOT NULL,
    "CategoryId"  INTEGER NOT NULL REFERENCES "Categories"("Id") ON DELETE RESTRICT
);
CREATE INDEX "IX_Transactions_CategoryId" ON "Transactions" ("CategoryId");
CREATE INDEX "IX_Transactions_Date" ON "Transactions" ("Date");
CREATE INDEX "IX_Transactions_Date_Id" ON "Transactions" ("Date", "Id");
```

### Migrations

| Migration | Description |
|-----------|------------|
| `InitialCreate` | Creates Categories + Transactions tables, seeds "Uncategorized" |

Migrations are **automatically applied on startup** in `Program.cs`.

### Connection String

Set via environment variable `ConnectionStrings__DefaultConnection`:

```
Host=postgres;Port=5432;Database=financedb_dev;Username=ft_dbadmin;Password=<pw>
```

## Exception Handling Middleware

The `ExceptionHandlingMiddleware` maps domain exceptions to HTTP responses using RFC 7807 ProblemDetails:

| Exception | HTTP Status |
|-----------|------------|
| `KeyNotFoundException` | 404 Not Found |
| `InvalidOperationException` | 409 Conflict |
| `ArgumentException` | 400 Bad Request |
| All other exceptions | 500 Internal Server Error |

## Program.cs — Core Configuration

Key setup steps:
1. Register Application layer DI (`AddApplication()`)
2. Register Infrastructure layer DI (`AddInfrastructure(connectionString)`)
3. Add controllers with `JsonStringEnumConverter`
4. Add OpenAPI and health checks
5. Configure forwarded headers (for Traefik)
6. Register `ExceptionHandlingMiddleware`
7. Enable Scalar API docs in Development
8. Auto-apply EF Core migrations on startup

## Dockerfile (Multi-Stage)

| Stage | Base Image | Purpose |
|-------|-----------|---------|
| `dev` | `dotnet/sdk:10.0` | Hot reload with `dotnet watch` |
| `debug` | `dotnet/sdk:10.0` | Stable process for debugger attach |
| `build` | `dotnet/sdk:10.0` | Compile release build |
| `prod` | `dotnet/aspnet:10.0` | Minimal runtime image |

The `prod` stage runs on port 8080 (`ASPNETCORE_URLS=http://+:8080`).

## Repository Pattern

Repositories are defined as interfaces in the Domain layer and implemented in the Infrastructure layer:

- `ICategoryRepository` / `CategoryRepository`
- `ITransactionRepository` / `TransactionRepository`

**Key repository methods:**
- `GetAllAsync()` / `GetAllNewestFirstAsync()`
- `GetByIdAsync(id)` — uses `AsNoTracking` for read queries
- `GetByNameAsync(name)` — category lookup by name
- `GetByCategoryIdAsync(categoryId)` — transactions for a category
- `AddAsync()`, `Update()`, `Remove()`, `SaveChangesAsync()`

## Service Layer

Services live in the Application layer and orchestrate business logic:

- **TransactionService**: CRUD with FK validation (checks category exists)
- **CategoryService**: CRUD with business rules (no delete/rename of default category, orphan reassignment)

Both are registered as `Scoped` via `DependencyInjection.cs`.
