# Roadmap

## v0.2 — Clean Architecture Monolith

Goal: Refactored codebase with proper architecture and K8s deployment.

### Completed
- [x] Backend: ASP.NET Core 10 with Clean Architecture (4 projects)
- [x] Database: PostgreSQL 16 with EF Core 10 migrations
- [x] Frontend: Vue 3 + Quasar 2 + TypeScript + Vite 7
- [x] CRUD: Transactions and categories with full lifecycle
- [x] Exception handling middleware (RFC 7807 ProblemDetails)
- [x] Repository pattern with DI
- [x] Docker: Multi-stage builds (dev, debug, build, prod)
- [x] K3s deployment on Raspberry Pi
- [x] Kustomize overlays (dev + prod)
- [x] CI/CD: GitHub Actions with ARM64 cross-compilation
- [x] GitOps: Flux CD for automated deployments
- [x] Cloudflare Tunnel: Remote access without port forwarding
- [x] Traefik: Subdomain-based routing (choam-dev / choam.chrispicloud.dev)
- [x] Health check endpoint (`/health`) with K8s probes
- [x] SPA routing with nginx
- [x] Documentation (this wiki)

## v0.5 — Frontend Redesign

Goal: CHOAM-branded UI with multi-page navigation.

### Completed
- [x] CHOAM design system (JetBrains Mono, dusty bronze/sand gold palette, dark theme)
- [x] Multi-page routing: Ledger (`/`), Chat (`/chat`), Analytics (`/analytics`), Settings (`/settings`)
- [x] Desktop navigation (CHOAM logo → root, nav links for Chat/Analytics/Settings)
- [x] Mobile bottom tab bar with icons
- [x] Banking-style amount input (cents-based, digits shift right)
- [x] Random avatar system (pixel-art icons, sessionStorage persistence)
- [x] PWA icons updated to CHOAM crest
- [x] Subdomain migration from path-based to subdomain-based routing
- [x] MonthPicker redesign (minimalist, no underline)
- [x] Responsive layout refinements (KPI cards, header stacking)

---

## v1.0 — Authentication & Authorization

Goal: Secure multi-user access with Keycloak SSO.

### Completed

#### Keycloak (Central Identity Provider)
- [x] Keycloak deployment on K8s (`keycloak` namespace)
- [x] Realm configuration (choam realm, clients, roles)
- [x] Subdomain: `auth.chrispicloud.dev`
- [x] Dedicated PostgreSQL StatefulSet (separate database)
- [x] Roles: `director` (sees all ledgers) and `agent` (own ledger only)

#### Backend
- [x] JWT validation middleware (Keycloak-issued tokens)
- [x] `AppUser` domain entity (Keycloak `sub` as PK)
- [x] `UserId` on Transaction and Category entities (user-scoped data)
- [x] `ICurrentUserService` (reads claims from JWT)
- [x] User-scoped repository queries
- [x] `[Authorize]` on all controllers
- [x] `UserProvisioningMiddleware` (auto-create user + default category on first login)

#### Frontend
- [x] OIDC login flow (Authorization Code + PKCE via `oidc-client-ts`)
- [x] `useAuth` composable (token state, login/logout/refresh)
- [x] Router guard (unauthenticated → redirect to Keycloak login)
- [x] User info in navbar (avatar, username from JWT, logout)
- [x] Bearer token injection in HTTP client
- [x] `automaticSilentRenew` for token refresh

#### Infrastructure
- [x] Local dev setup: `compose.db-only.yml` for standalone Postgres + pgAdmin

---

## v2.0 — AI Chat

Goal: AI-assisted transaction creation via natural language and image input.

### Completed

#### Backend
- [x] `ChatService` with dynamic system prompt (user categories, current date)
- [x] `OllamaClient` with streaming HTTP (IAsyncEnumerable)
- [x] `ChatController` with SSE streaming (`POST /api/chat`)
- [x] LLM output validation (JSON extraction, field validation, category resolution)
- [x] Ollama availability check (`GET /api/chat/available`, AllowAnonymous)
- [x] Ollama config in `appsettings.json` (URL, model)

#### Frontend
- [x] `ChatPage.vue` with streaming chat UI
- [x] `chatService.ts` SSE streaming client
- [x] `useChat.ts` composable (session-scoped state, survives route changes)
- [x] Proposal Card (Confirm / Edit / Discard)
- [x] Edit opens `TransactionForm` dialog with pre-filled values
- [x] Confirm creates transaction via existing `POST /api/transactions`
- [x] AI availability indicator (Online/Offline)

#### Infrastructure
- [x] Ollama installed locally (RTX 5080, llama3.1:8b Q4_K_M)

### Planned
- [ ] Secure tunnel between Pi and PC (Tailscale/WireGuard) for K8s deployment
- [ ] Availability detection on K8s (AI features disabled when PC offline)
- [ ] Image upload → AI reads receipts/invoices via vision model
- [ ] Function calling / tool use for structured data extraction
- [ ] Server-side conversation storage

### Portability
- [ ] Architecture designed for transfer to work K8s (SharePoint task creation MVP)
- [ ] Swappable tool definitions (CHOAM API → SharePoint API)
- [ ] Swappable LLM backend (local Ollama → on-prem Ollama with T4 GPUs)

---

## v3.0 — Stable Platform

Goal: Production-ready application with tests, logging, and improved UX.

### Backend
- [ ] Logging with Serilog (structured logging)
- [ ] Unit tests (xUnit) and integration tests
- [ ] Input validation (FluentValidation or Data Annotations)
- [ ] Pagination for transaction list

### Frontend
- [ ] Error boundaries / global error handling
- [ ] Tests (Vitest)
- [ ] Dashboard / summary page (Analytics page with charts)

### Infrastructure
- [ ] Secure secrets management (Sealed Secrets or SOPS)
- [ ] Security headers

---

## v4.0 — Microservices & Events

Goal: Split monolith and add event-driven communication.

- [ ] Categories as a separate microservice
- [ ] API Gateway
- [ ] Event bus (RabbitMQ or Redis Streams)
- [ ] Outbox pattern for reliable event delivery

---

## v5.0 — Observability & Hardening

Goal: Production-grade monitoring and logging.

- [ ] Monitoring: Prometheus + Grafana
- [ ] Centralized logging: Loki
- [ ] Distributed tracing
- [ ] Production CI/CD hardening
