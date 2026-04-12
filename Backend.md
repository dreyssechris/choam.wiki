# Backend — CHOAM API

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
├── Choam.Domain/                # Domain Layer
│   ├── Entities/
│   │   ├── AppUser.cs                    # User entity (Keycloak sub as PK)
│   │   ├── Category.cs                   # Category entity (user-scoped)
│   │   ├── Transaction.cs                # Transaction entity (user-scoped)
│   │   └── TransactionType.cs            # Income, Expense, Investment
│   └── Interfaces/
│       ├── IAppUserRepository.cs         # User repository contract
│       ├── ICategoryRepository.cs        # Category repository contract
│       └── ITransactionRepository.cs     # Transaction repository contract
│
├── Choam.Application/           # Application Layer
│   ├── Dtos/
│   │   ├── CategoryCreateDto.cs          # Request DTO
│   │   ├── CategoryReadDto.cs            # Response DTO
│   │   ├── ChatRequestDto.cs             # Chat request + message history
│   │   ├── TransactionCreateDto.cs       # Request DTO
│   │   └── TransactionReadDto.cs         # Response DTO
│   ├── Interfaces/
│   │   ├── ICategoryService.cs           # Service interface
│   │   ├── IChatService.cs               # Chat service interface
│   │   ├── ICurrentUserService.cs        # Current user from JWT claims
│   │   ├── IOllamaClient.cs              # Ollama HTTP client interface
│   │   └── ITransactionService.cs        # Service interface
│   ├── Services/
│   │   ├── CategoryService.cs            # Service implementation
│   │   ├── ChatService.cs                # Chat: prompt building, JSON validation
│   │   └── TransactionService.cs         # Service implementation
│   ├── Mapping/
│   │   └── MappingExtensions.cs          # Entity ↔ DTO mapping
│   └── DependencyInjection.cs            # AddApplication() extension
│
├── Choam.Infrastructure/        # Infrastructure Layer
│   ├── Data/
│   │   ├── AppDbContext.cs               # EF Core DbContext
│   │   └── Configurations/
│   │       ├── AppUserConfiguration.cs   # User entity config
│   │       ├── CategoryConfiguration.cs  # Category entity config
│   │       └── TransactionConfiguration.cs
│   ├── Repositories/
│   │   ├── AppUserRepository.cs          # User repository
│   │   ├── CategoryRepository.cs         # Category repository
│   │   └── TransactionRepository.cs      # Transaction repository
│   ├── Migrations/                       # EF Core migrations
│   └── DependencyInjection.cs            # AddInfrastructure() extension
│
├── Choam.Presentation/          # Presentation Layer
│   ├── Controllers/
│   │   ├── CategoryController.cs         # Category endpoints [Authorize]
│   │   ├── ChatController.cs             # Chat SSE endpoint [Authorize]
│   │   └── TransactionController.cs      # Transaction endpoints [Authorize]
│   ├── Middleware/
│   │   ├── ExceptionHandlingMiddleware.cs
│   │   └── UserProvisioningMiddleware.cs # Auto-create user on first login
│   ├── Services/
│   │   ├── CurrentUserService.cs         # ICurrentUserService (reads JWT claims)
│   │   └── OllamaClient.cs              # IOllamaClient (streaming HTTP to Ollama)
│   ├── Program.cs                        # Entry point + auth pipeline
│   ├── appsettings.json                  # Configuration (Keycloak, Ollama)
│   ├── Dockerfile                        # Multi-stage build
│   └── Choam.Presentation.csproj
│
└── Choam.slnx                   # Solution file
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
- All endpoints require authentication (`[Authorize]`) — returns 401 without valid JWT
- All data is scoped to the authenticated user (via `ICurrentUserService.UserId`)
- Deleting a category reassigns its transactions to the user's `"Uncategorized"` category
- The default category `"Uncategorized"` cannot be deleted or renamed
- Category names must be unique per user

### Transactions

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------------|-------------|----------|
| `GET` | `/api/transactions` | Get all (newest first) | — | `TransactionReadDto[]` |
| `GET` | `/api/transactions/{id}` | Get by ID | — | `TransactionReadDto` |
| `POST` | `/api/transactions` | Create transaction | `TransactionCreateDto` | `TransactionReadDto` (201) |
| `PUT` | `/api/transactions/{id}` | Update transaction | `TransactionCreateDto` | `TransactionReadDto` |
| `DELETE` | `/api/transactions/{id}` | Delete transaction | — | 204 No Content |

### Chat (AI)

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|------------|-------------|----------|
| `POST` | `/api/chat` | Stream AI chat response | `ChatRequestDto` | SSE stream (`text/event-stream`) |
| `GET` | `/api/chat/available` | Check if Ollama is reachable | — | `boolean` |

**`POST /api/chat`** streams Server-Sent Events:

| Event | Data | Description |
|-------|------|-------------|
| `token` | `{"content": "..."}` | One token from the LLM response |
| `done` | `{"proposal": TransactionCreateDto \| null}` | Stream complete, includes parsed proposal if response was a valid transaction |

**Request body:**
```json
{
  "message": "25 Euro bei Rewe für Lebensmittel",
  "history": [
    {"role": "user", "content": "previous message"},
    {"role": "assistant", "content": "previous response"}
  ]
}
```

**How it works:**
1. `ChatService` builds a dynamic system prompt (current date, user's categories, username)
2. Sends messages to Ollama via `OllamaClient` (streaming HTTP)
3. Streams tokens back to the frontend as SSE events
4. After stream completes, `TryParseProposalAsync` validates the full response:
   - Extracts JSON (handles markdown fences, surrounding text)
   - Validates fields (`title`, `amount`, `type` against `TransactionType` enum)
   - Resolves category name to `categoryId` (falls back to "Uncategorized")
5. Returns the proposal as a `TransactionCreateDto` in the `done` event

**Special behaviors:**
- `POST /api/chat` requires authentication — the system prompt uses the user's categories and username
- `GET /api/chat/available` is `[AllowAnonymous]` — no user context needed
- LLM output is treated as an untrusted external boundary (validated and sanitized)
- The AI never creates transactions directly — it only proposes (Human-in-the-Loop)

### Health

| Method | Endpoint | Description |
|--------|----------|------------|
| `GET` | `/health` | Health check (used by K8s probes) |

## Domain Entities

### AppUser

```csharp
public class AppUser
{
    public string Id { get; set; }        // Keycloak sub (UUID)
    public string UserName { get; set; }
    public string Email { get; set; }
    public DateTime FirstLogin { get; set; }
    public ICollection<Transaction> Transactions { get; set; }
    public ICollection<Category> Categories { get; set; }
}
```

The `Id` is the Keycloak `sub` claim (UUID string, max 36 chars). Users are auto-provisioned on first login via `UserProvisioningMiddleware` — not created through the API.

### Category

```csharp
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string UserId { get; set; }    // FK → AppUser
    public AppUser User { get; set; }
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
    public string UserId { get; set; }    // FK → AppUser
    public AppUser User { get; set; }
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
-- Users (provisioned automatically on first login)
CREATE TABLE "Users" (
    "Id"         CHARACTER VARYING(36) PRIMARY KEY,
    "UserName"   TEXT NOT NULL,
    "Email"      TEXT NOT NULL,
    "FirstLogin" TIMESTAMP WITH TIME ZONE NOT NULL
);

-- Categories (user-scoped)
CREATE TABLE "Categories" (
    "Id"     INTEGER PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    "Name"   TEXT NOT NULL,
    "UserId" CHARACTER VARYING(36) NOT NULL REFERENCES "Users"("Id") ON DELETE CASCADE
);
CREATE UNIQUE INDEX "IX_Categories_UserId_Name" ON "Categories" ("UserId", "Name");

-- Transactions (user-scoped)
CREATE TABLE "Transactions" (
    "Id"          INTEGER PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    "Title"       TEXT NOT NULL,
    "Amount"      NUMERIC(18,2) NOT NULL,
    "Description" TEXT,
    "Date"        TIMESTAMP WITH TIME ZONE NOT NULL,
    "Type"        TEXT NOT NULL,
    "CategoryId"  INTEGER NOT NULL REFERENCES "Categories"("Id") ON DELETE RESTRICT,
    "UserId"      CHARACTER VARYING(36) NOT NULL REFERENCES "Users"("Id") ON DELETE CASCADE
);
CREATE INDEX "IX_Transactions_CategoryId" ON "Transactions" ("CategoryId");
CREATE INDEX "IX_Transactions_Date" ON "Transactions" ("Date");
CREATE INDEX "IX_Transactions_Date_Id" ON "Transactions" ("Date", "Id");
CREATE INDEX "IX_Transactions_UserId" ON "Transactions" ("UserId");
```

### Key Constraints

- `Users.Id` = Keycloak `sub` (UUID), max 36 chars
- `Categories` unique index on `(UserId, Name)` — category names unique per user
- `ON DELETE CASCADE` on User → all user data deleted when user is removed
- `ON DELETE RESTRICT` on Category → must reassign transactions before deleting category

### Migrations

| Migration | Description |
|-----------|------------|
| `InitialCreate` | Creates Users, Categories, Transactions tables with user-scoped data |

Migrations are **automatically applied on startup** in `Program.cs`.

### Connection String

Set via environment variable `ConnectionStrings__DefaultConnection`:

```
Host=localhost;Port=5432;Database=choam_db;Username=choam_admin;Password=<pw>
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
3. Configure JWT Bearer authentication (Keycloak OIDC) — see [[Authentication]]
4. Register `ICurrentUserService` (scoped, reads JWT claims from HttpContext)
5. Add controllers with `JsonStringEnumConverter`
6. Add OpenAPI and health checks
7. Configure forwarded headers (for Traefik)
8. Register `ExceptionHandlingMiddleware`
9. Auto-apply EF Core migrations on startup
10. Middleware pipeline: `Authentication → Authorization → UserProvisioning → Controllers`
11. Enable Scalar API docs in Development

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

- `IAppUserRepository` / `AppUserRepository`
- `ICategoryRepository` / `CategoryRepository`
- `ITransactionRepository` / `TransactionRepository`

All read methods on Category and Transaction require a `userId` parameter to enforce data isolation:

```csharp
Task<List<Transaction>> GetAllNewestFirstAsync(string userId, CancellationToken ct);
Task<Transaction?> GetByIdAsync(int id, string userId, CancellationToken ct);
Task<List<Category>> GetAllAsync(string userId, CancellationToken ct);
Task<Category?> GetByNameAsync(string name, string userId, CancellationToken ct);
```

Write methods (`AddAsync`, `Update`, `Remove`) don't need `userId` — the entity already has it set by the service layer.

## Service Layer

Services live in the Application layer and orchestrate business logic. All services receive `ICurrentUserService` to scope data to the authenticated user:

- **TransactionService**: CRUD with FK validation, sets `UserId` on create
- **CategoryService**: CRUD with business rules (no delete/rename of Uncategorized, orphan reassignment to user's Uncategorized)

Both are registered as `Scoped` via `DependencyInjection.cs`.
