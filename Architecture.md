# Architecture

## System Overview

CHOAM follows **Clean Architecture** on the backend and a layered component architecture on the frontend. All services run as containers in a **K3s cluster** on a Raspberry Pi, with **Flux CD** handling GitOps deployments.

```
┌──────────────────────────────────────────────────────────────┐
│                        Internet                              │
│                    (HTTPS via Cloudflare)                    │
└──────────────────────┬───────────────────────────────────────┘
                       │
                Cloudflare Tunnel
                       │
┌──────────────────────▼───────────────────────────────────────┐
│             Traefik Ingress Controller                       │
│                (built-in with K3s)                           │
│                                                              │
│   auth.chrispicloud.dev    →  keycloak:8080  (Keycloak)     │
│   choam.chrispicloud.dev/* →  web:80         (nginx + SPA)  │
│   choam.chrispicloud.dev/api/* → api:8080    (ASP.NET Core) │
└──────┬──────────────────┬─────────────────┬──────────────────┘
       │                  │                 │
┌──────▼──────┐    ┌──────▼──────┐   ┌──────▼──────┐
│  Keycloak   │    │  Frontend   │   │   Backend   │
│  (SSO/OIDC) │    │  Vue 3 +    │   │ ASP.NET     │
│  Port 8080  │    │  Quasar 2   │   │ Core 10     │
└──────┬──────┘    │  Port 80    │   │ Port 8080   │
       │           └─────────────┘   └──────┬──────┘
       │                                    │
       └──────────────┬─────────────────────┘
               ┌──────▼──────┐
               │ PostgreSQL  │
               │    16       │
               │  Port 5432  │
               └─────────────┘
```

### Planned: AI Service (v2.0)

```
┌─ Raspberry Pi K3s ──────────────────────┐
│  AI Service (REST API)                  │
│    ├─ Authenticated via Keycloak JWT    │
│    ├─ Proxies LLM requests to Ollama   │
│    └─ Human-in-the-Loop confirmation   │
└──────────────────┬──────────────────────┘
                   │ WireGuard/Tailscale
┌─ Local PC ───────▼──────────────────────┐
│  Ollama (NVIDIA RTX 5080)               │
│    ├─ Text models (llama3, mistral)     │
│    └─ Vision models (llava)             │
│  Available only when PC is online       │
└─────────────────────────────────────────┘
```

## Backend — Clean Architecture

The backend is split into four projects following Clean Architecture principles:

```
┌──────────────────────────┐
│    Presentation Layer    │  ASP.NET Core API, Controllers, Middleware
├──────────────────────────┤
│    Application Layer     │  Services, DTOs, Use Cases
├──────────────────────────┤
│    Infrastructure Layer  │  EF Core, Repositories, Database Config
├──────────────────────────┤
│      Domain Layer        │  Entities, Enums, Interfaces
└──────────────────────────┘
```

| Project | Responsibility |
|---------|---------------|
| `Choam.Domain` | Entities (`AppUser`, `Transaction`, `Category`), enums, repository interfaces |
| `Choam.Application` | Services, DTOs, `ICurrentUserService`, DI registration — orchestrates use cases |
| `Choam.Infrastructure` | EF Core DbContext, repository implementations, migrations |
| `Choam.Presentation` | ASP.NET Core host, controllers, auth pipeline, `UserProvisioningMiddleware`, `CurrentUserService` |

**Dependency rule:** Each layer only depends on the layer below it. Domain has zero dependencies.

## Frontend — Layered Architecture

```
┌──────────────┐
│  Pages       │  Page composition, layout, modal state
├──────────────┤
│  Components  │  Presentation, callbacks via props/emits
├──────────────┤
│  Composables │  Vue Query wrappers, caching, mutations
├──────────────┤
│  API Layer   │  REST client services, fetch abstraction
├──────────────┤
│  Contracts   │  TypeScript interfaces/types
└──────────────┘
```

### Pages

| Route | Page | Status |
|-------|------|--------|
| `/` | TransactionsPage (Ledger) | Implemented |
| `/chat` | ChatPage | Placeholder |
| `/analytics` | AnalyticsPage | Placeholder |
| `/settings` | SettingsPage | Placeholder |

### Design

The frontend uses a custom CHOAM-branded dark theme: JetBrains Mono font, dusty bronze/sand gold color palette, sharp corners, and a film grain overlay. Navigation uses a top bar on desktop and a bottom tab bar on mobile. PWA icons feature the CHOAM crest.

## Services

### Frontend (`web`)
- **Technology:** Vue 3 + Quasar 2 + TypeScript + Vite 7
- **Purpose:** Single Page Application for transaction and category management
- **Communication:** REST calls to the backend via `/api/*`
- **Production:** Static build served by nginx
- **Routing Base Path:** `/` (subdomain-based routing)

### Backend (`api`)
- **Technology:** ASP.NET Core 10 + Entity Framework Core 10
- **Purpose:** RESTful API for CRUD operations
- **Communication:** Direct connection to PostgreSQL
- **Health Check:** `/health` endpoint
- **Port:** 8080

### Database (`postgres`)
- **Technology:** PostgreSQL 16 (Alpine)
- **Purpose:** Persistent data storage
- **Deployment:** K8s StatefulSet with 5Gi PVC
- **Migrations:** EF Core Migrations, auto-applied on startup

## Networking & Routing

### Production / Dev (Raspberry Pi)

```
Browser → Cloudflare → Tunnel → Traefik Ingress → K8s Services
```

- Cloudflare Tunnel establishes the connection (no port forwarding required)
- Traefik routes based on hostname (subdomain-based routing)
- `choam-dev.chrispicloud.dev/api/*` → API service
- `choam-dev.chrispicloud.dev/*` → Web service (SPA served from root)
- No prefix stripping needed

### Local Development (Docker Compose)

```
Browser → localhost:5173 (Vite Dev Server)
                 ↓ Vite Proxy (/api)
         localhost:8080 (API) → db:5432
```

- Frontend and backend run on directly mapped ports
- Vite proxy forwards `/api` requests to the backend
- pgAdmin available at `localhost:8081`

## Data Model

```
┌──────────────┐
│   AppUser    │
├──────────────┤
│ Id (PK)      │  ← Keycloak sub (UUID)
│ UserName     │
│ Email        │
│ FirstLogin   │
└──────┬───────┘
       │ 1:N
       ├──────────────────────────────┐
       │                              │
┌──────▼──────┐       1:N       ┌─────▼────────┐
│  Category   │◄────────────────│ Transaction  │
├─────────────┤                 ├──────────────┤
│ Id (PK)     │                 │ Id (PK)      │
│ Name        │                 │ Title        │
│ UserId (FK) │                 │ Amount       │
└─────────────┘                 │ Description  │
                                │ Date         │
  UQ(UserId, Name)              │ Type (Enum)  │
                                │ CategoryId   │
                                │ UserId (FK)  │
                                └──────────────┘
```

**TransactionType:** `Income` | `Expense` | `Investment`

- All data is user-scoped — each user only sees their own categories and transactions
- `AppUser` is auto-provisioned on first login (Keycloak `sub` as PK)
- Each user gets a default `"Uncategorized"` category on first login
- Deleting a category reassigns its transactions to the user's Uncategorized
- Category names are unique per user
- Transactions are sorted newest-first by default

## Deployment Pipeline

```
Developer pushes to main
        │
        ▼
GitHub Actions (ci.yml)           ← PR: lint + build checks
GitHub Actions (cd-dev.yml)       ← Push to main: build ARM64 images → GHCR
        │                            Update dev kustomization.yaml with SHA tag
        ▼
Flux CD detects git change (1m interval)
        │
        ▼
K3s applies updated manifests → new images pulled → pods restarted
```

**Production:** Triggered by git tags (`v*`), updates prod overlay with version tag.

## Planned Architecture Evolution

| Version | Architecture |
|---------|-------------|
| **v0.5** | Frontend redesign with CHOAM branding and multi-page navigation |
| **v1.0** | Authentication & Authorization — Keycloak SSO, OIDC, user-scoped data (current) |
| **v2.0** | AI Chat (Ollama on local PC, human-in-the-loop transaction creation) |
| **v3.0** | Stable Platform (tests, logging, validation, analytics dashboard) |
| **v4.0** | Microservices & Events (service extraction, API Gateway, event bus) |
| **v5.0** | Observability & Hardening (Prometheus, Grafana, Loki, tracing) |
