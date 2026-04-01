# Getting Started

This guide describes how to set up and run the CHOAM project locally.

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **Docker Desktop** | >= 4.x | Container runtime (PostgreSQL) |
| **Docker Compose** | >= 2.x (included in Docker Desktop) | Service orchestration |
| **Git** | >= 2.x | Version control |
| **.NET SDK** | 10.0.x (see `global.json`) | Backend |
| **Node.js** | >= 20.x | Frontend |
| **Visual Studio** | 2022+ | Backend IDE (recommended) |
| **VS Code** | Latest | Frontend IDE (recommended) |

### Recommended VS Code Extensions
- C# (ms-dotnettools.csharp) — for Dev Container
- ESLint (dbaeumer.vscode-eslint)
- Prettier (esbenp.prettier-vscode)
- Vue - Official (Vue.volar)

## Clone the Repository

```bash
git clone https://github.com/dreyssechris/choam.git
cd choam
```

## Environment Variables

Copy `.env.example` and adjust the values:

```bash
cp .env.example .env
```

| Variable | Description | Example |
|----------|------------|---------|
| `POSTGRES_USER` | Database user | `choam_admin` |
| `POSTGRES_PASSWORD` | Database password | `<secure_password>` |
| `POSTGRES_DB` | Database name | `choam_db` |
| `PGADMIN_DEFAULT_EMAIL` | pgAdmin login email | `admin@example.com` |
| `PGADMIN_DEFAULT_PASSWORD` | pgAdmin login password | `<secure_password>` |
| `ConnectionStrings__DefaultConnection` | EF Core connection string (Docker only) | `Host=db;Port=5432;Database=choam_db;Username=choam_admin;Password=<pw>` |

> **Important:** The `.env` file is in `.gitignore` and must never be committed.

## Running Locally

### Option 1: Local (Visual Studio + VS Code) — Recommended

Database runs in Docker, backend in Visual Studio, frontend in VS Code. Best IDE experience with full debugging support.

**1. Start the database (once):**

```bash
docker compose -f deploy/compose/compose.db-only.yml up -d
```

The container has `restart: unless-stopped` — it auto-starts with Docker Desktop from now on.

**2. Configure the backend:**

Create `src/Choam.Presentation/appsettings.Development.json` (gitignored):

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=choam_db;Username=choam_admin;Password=<your-password>"
  },
  "Keycloak": {
    "Authority": "https://auth.chrispicloud.dev/realms/choam",
    "Audience": "choam-web"
  }
}
```

**3. Start backend:** Open `Choam.slnx` in Visual Studio → F5

**4. Start frontend:**

```bash
cd src/choam-web
npm install
npm run dev
```

| Service | URL |
|---------|-----|
| Frontend (Vite) | http://localhost:5173 |
| Backend (API) | http://localhost:5184 |
| Scalar API Docs | http://localhost:5184/scalar/v1 |
| pgAdmin | http://localhost:8081 |
| PostgreSQL | localhost:5432 |

> The Vite dev server proxies `/api` requests to the backend automatically (`vite.config.ts`).

### Option 2: Docker Compose (All-in-Docker)

Everything runs in containers. No local .NET SDK or Node.js needed.

```bash
docker compose -f deploy/compose/compose.base.yml -f deploy/compose/compose.local.yml up --build
```

| Service | URL |
|---------|-----|
| Frontend (Vite) | http://localhost:5173 |
| Backend (API) | http://localhost:8080 |
| Scalar API Docs | http://localhost:8080/scalar/v1 |
| pgAdmin | http://localhost:8081 |

### Option 3: VS Code Dev Container

1. Open the project in VS Code
2. Click **"Reopen in Container"** (or `Ctrl+Shift+P` → "Dev Containers: Reopen in Container")
3. The container starts all dependent services (DB, API, Web) automatically
4. Use the terminal inside the container:

```bash
# Start backend
cd src/Choam.Presentation
dotnet watch run

# Start frontend (new terminal)
cd src/choam-web
npm install
npm run dev
```

## Database Migrations

EF Core migrations are **automatically applied on startup** (see `Program.cs`). For manual migration management:

```bash
cd src/Choam.Presentation

# Create a new migration
dotnet ef migrations add <MigrationName> --project ../Choam.Infrastructure

# Manually apply migrations
dotnet ef database update
```

## Configuration Files

| File | Purpose | Git-tracked? |
|------|---------|:------------:|
| `.env` | Docker Compose DB & pgAdmin credentials | No |
| `appsettings.json` | Base config (no secrets) | Yes |
| `appsettings.Development.json` | Local connection string & Keycloak config | No |
| `vite.config.ts` | Vite proxy target (defaults to `localhost:5184`) | Yes |

> In Docker Compose, `VITE_API_PROXY_TARGET` overrides the Vite proxy to point to the `api` container.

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
choam/
├── src/
│   ├── Choam.Domain/        # Entities, interfaces
│   ├── Choam.Application/   # Services, DTOs
│   ├── Choam.Infrastructure/# EF Core, repositories
│   ├── Choam.Presentation/  # ASP.NET Core API
│   └── choam-web/           # Vue 3 frontend
├── deploy/
│   ├── compose/                      # Docker Compose files
│   └── k8s/                          # Kubernetes manifests
├── .devcontainer/                    # VS Code Dev Container
├── .github/workflows/                # CI/CD pipelines
├── .env.example                      # Environment template
├── global.json                       # .NET SDK version pin
└── Choam.slnx               # .NET solution file
```

For details on individual components, see [[Backend]], [[Frontend]], and [[Infrastructure]].
