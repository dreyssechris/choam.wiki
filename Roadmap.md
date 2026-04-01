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

## v0.5 — Frontend Redesign (Current)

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

## v1.0 — Stable Monolith

Goal: Production-ready application with tests, logging, and improved UX.

### Backend
- [ ] Logging with Serilog (structured logging)
- [ ] Unit tests (xUnit)
- [ ] Integration tests
- [ ] Input validation (FluentValidation or Data Annotations)
- [ ] Pagination for transaction list

### Frontend
- [ ] Error boundaries / global error handling
- [ ] Improved loading and error states
- [ ] Tests (Vitest)
- [ ] Accessibility (a11y) improvements
- [ ] Dashboard / summary page (charts with Apache ECharts)
- [x] PWA: Installable app with offline caching (see [[PWA]])

### Infrastructure
- [ ] HTTPS and security headers
- [ ] Secure secrets management (Sealed Secrets or SOPS)
- [ ] Backup strategy for PostgreSQL

---

## v1.0 — Authentication & Authorization

Goal: Secure multi-user access with Keycloak SSO.

### Keycloak (Central Identity Provider)
- [ ] Keycloak deployment on K8s (`keycloak` namespace)
- [ ] Realm configuration (choam realm, clients, roles)
- [ ] Subdomain: `auth.chrispicloud.dev`
- [ ] Shares PostgreSQL instance (separate database)
- [ ] Roles: `Admin` (sees all ledgers) and `Member` (own ledger only)

### Backend
- [ ] JWT validation middleware (Keycloak-issued tokens)
- [ ] `AppUser` domain entity
- [ ] `UserId` on Transaction entity (user-scoped data)
- [ ] `ICurrentUserService` (reads claims from JWT)
- [ ] User-scoped repository queries
- [ ] `[Authorize]` on all controllers
- [ ] Data migration: assign existing transactions to admin user

### Frontend
- [ ] OIDC login flow (Authorization Code + PKCE via Keycloak)
- [ ] `useAuth` composable (token state, login/logout/refresh)
- [ ] Router guard (unauthenticated → redirect to Keycloak login)
- [ ] Real user info in navbar (display name, logout button)
- [ ] Bearer token injection in HTTP client + 401 retry with refresh

---

## v2.0 — AI Chat

Goal: AI-assisted transaction creation via natural language and image input.

### Architecture
- [ ] AI Service (lightweight container on K8s, proxies to Ollama)
- [ ] Ollama running on local PC (NVIDIA RTX 5080) — not on Pi
- [ ] Secure tunnel between Pi and PC (Tailscale/WireGuard)
- [ ] Availability detection (AI features disabled when PC offline)
- [ ] Authenticated via Keycloak SSO (same tokens as CHOAM)

### Chat Features
- [ ] `/chat` page: conversational interface for transaction management
- [ ] Text prompt → AI extracts transaction fields (title, amount, date, category, type)
- [ ] Image upload → AI reads receipts/invoices via vision model
- [ ] **Human-in-the-Loop**: AI proposes action → user reviews preview → user confirms
- [ ] Confirm creates transaction via CHOAM API, edit opens pre-filled form, cancel discards
- [ ] Function calling / tool use for structured data extraction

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
