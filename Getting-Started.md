# Getting Started

This guide describes how to set up and run the Finance Tracker project locally.

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **Docker Desktop** | >= 4.x | Container runtime |
| **Docker Compose** | >= 2.x (included in Docker Desktop) | Service orchestration |
| **Git** | >= 2.x | Version control |
| **.NET SDK** | 10.0.x (see `global.json`) | Backend development (optional) |
| **Node.js** | >= 20.x | Frontend development (optional) |
| **VS Code** | Latest | Recommended editor |

### Recommended VS Code Extensions
- C# (ms-dotnettools.csharp)
- ESLint (dbaeumer.vscode-eslint)
- Prettier (esbenp.prettier-vscode)
- Vue - Official (Vue.volar)

## Clone the Repository

```bash
git clone https://github.com/dreyssechris/finance-tracker.git
cd finance-tracker
```

## Environment Variables

Copy `.env.example` and adjust the values:

```bash
cp .env.example .env
```

| Variable | Description | Example |
|----------|------------|---------|
| `POSTGRES_USER` | Database user | `ft_dbadmin` |
| `POSTGRES_PASSWORD` | Database password | `<secure_password>` |
| `POSTGRES_DB` | Database name | `financedb_dev` |
| `PGADMIN_DEFAULT_EMAIL` | pgAdmin login email | `admin@example.com` |
| `PGADMIN_DEFAULT_PASSWORD` | pgAdmin login password | `<secure_password>` |
| `ConnectionStrings__DefaultConnection` | EF Core connection string | `Host=db;Port=5432;Database=financedb_dev;Username=ft_dbadmin;Password=<pw>` |

> **Important:** The `.env` file is in `.gitignore` and must never be committed.

## Running Locally

### Option 1: Docker Compose (Recommended)

```bash
docker compose -f deploy/compose/compose.base.yml -f deploy/compose/compose.local.yml up --build
```

Once running:

| Service | URL |
|---------|-----|
| Frontend (Vite) | http://localhost:5173/financetracker/ |
| Backend (API) | http://localhost:8080 |
| Scalar API Docs | http://localhost:8080/scalar/v1 |
| pgAdmin | http://localhost:8081 |
| PostgreSQL | localhost:5433 (for external DB tools) |

### Option 2: VS Code Dev Container

1. Open the project in VS Code
2. VS Code detects the `.devcontainer` configuration automatically
3. Click **"Reopen in Container"** (or `Cmd+Shift+P` → "Dev Containers: Reopen in Container")
4. The container starts all dependent services (DB, API, Web) automatically
5. Use the terminal inside the container:

```bash
# Start backend
cd src/FinanceTracker.Presentation
dotnet watch run

# Start frontend (new terminal)
cd src/financetracker-web
npm install
npm run dev
```

### Option 3: Native (Without Docker)

**Prerequisites:** PostgreSQL must be running separately.

**Backend:**
```bash
cd src/FinanceTracker.Presentation

# Set connection string (User Secrets or environment variable)
dotnet user-secrets set "ConnectionStrings:DefaultConnection" \
  "Host=localhost;Port=5432;Database=financedb_dev;Username=ft_dbadmin;Password=<pw>"

dotnet restore ../FinanceTracker.slnx
dotnet run
```

**Frontend:**
```bash
cd src/financetracker-web
npm install
npm run dev
```

## Database Migrations

EF Core migrations are **automatically applied on startup** (see `Program.cs`). For manual migration management:

```bash
cd src/FinanceTracker.Presentation

# Create a new migration
dotnet ef migrations add <MigrationName> --project ../FinanceTracker.Infrastructure

# Manually apply migrations
dotnet ef database update
```

## Debugging

### Backend (Docker)

```bash
docker compose -f deploy/compose/compose.base.yml \
  -f deploy/compose/compose.local.yml \
  -f deploy/compose/compose.debug.yml up --build
```

The `debug` target starts the API without `dotnet watch`, allowing a debugger to attach.

### Frontend

- **Vue DevTools:** Browser extension for inspecting Vue components
- **TanStack Query DevTools:** Built into the app for inspecting query cache
- **Browser DevTools:** Network tab for API calls, Console for errors

### API Testing

- **Scalar UI:** Available at `http://localhost:8080/scalar/v1` in Development mode
- Interactive API documentation with request builder

## Project Structure (Overview)

```
finance-tracker/
├── src/
│   ├── FinanceTracker.Domain/        # Entities, interfaces
│   ├── FinanceTracker.Application/   # Services, DTOs
│   ├── FinanceTracker.Infrastructure/# EF Core, repositories
│   ├── FinanceTracker.Presentation/  # ASP.NET Core API
│   └── financetracker-web/           # Vue 3 frontend
├── deploy/
│   ├── compose/                      # Docker Compose files
│   └── k8s/                          # Kubernetes manifests
├── .devcontainer/                    # VS Code Dev Container
├── .github/workflows/                # CI/CD pipelines
├── .env.example                      # Environment template
├── global.json                       # .NET SDK version pin
└── FinanceTracker.slnx               # .NET solution file
```

For details on individual components, see [[Backend]], [[Frontend]], and [[Infrastructure]].
