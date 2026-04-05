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

## Authentication in Local Development

Local development uses the **production Keycloak instance** on the K3s cluster — there is no local Keycloak container.

### How It Works

```
Browser (localhost:5173)
  → Redirect to auth.chrispicloud.dev (Keycloak on Pi, via Cloudflare Tunnel)
  → User logs in on Keycloak
  → Redirect back to http://localhost:5173/auth/callback
  → JWT stored in localStorage
  → API calls to localhost:5184 with Bearer token
  → Backend validates JWT against Keycloak's public key (cached on startup)
```

### Why This Works

| Component | Configuration |
|-----------|--------------|
| **Frontend (`authService.ts`)** | `authority` defaults to `https://auth.chrispicloud.dev/realms/choam`. `redirect_uri` uses `window.location.origin`, so it resolves to `http://localhost:5173/auth/callback` automatically. |
| **Keycloak Client (`choam-web`)** | Valid redirect URIs include `http://localhost:5173/*`. Web origins include the same, allowing CORS for token requests. |
| **Backend (`appsettings.Development.json`)** | `Authority` points to `https://auth.chrispicloud.dev/realms/choam`. On startup, the JWT middleware fetches the OIDC discovery document and caches Keycloak's public signing key. |

### Prerequisites

- The **Raspberry Pi** must be running with Keycloak and the Cloudflare Tunnel active
- `auth.chrispicloud.dev` must be reachable from the dev machine
- Without the Pi, local login is **not possible** — the app will redirect to Keycloak and fail

### Environment Overrides

The Keycloak authority and client ID can be overridden via environment variables if needed (e.g., for a local Keycloak instance in the future):

| Variable | Default | Purpose |
|----------|---------|---------|
| `VITE_KEYCLOAK_AUTHORITY` | `https://auth.chrispicloud.dev/realms/choam` | OIDC authority URL |
| `VITE_KEYCLOAK_CLIENT_ID` | `choam-web` | Keycloak client ID |

These can be set in a `.env.local` file in `src/choam-web/` (gitignored by Vite).

---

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
