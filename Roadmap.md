# Roadmap

## v0.2 — Clean Architecture Monolith (Current)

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
- [x] Traefik: Ingress with path-based routing and prefix stripping
- [x] Health check endpoint (`/health`) with K8s probes
- [x] SPA routing with nginx and Traefik prefix handling

### Open
- [ ] Documentation (this wiki)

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

## v2.0 — Microservices Extraction

Goal: Split monolith into independent services.

- [ ] Categories as a separate microservice
- [ ] API Gateway (Traefik or dedicated gateway)
- [ ] Service-to-service communication
- [ ] Separate databases per service

---

## v3.0 — Event-Driven Architecture

Goal: Scalable event-based communication between services.

- [ ] Transactions as a separate microservice
- [ ] Event bus (RabbitMQ or Redis Streams)
- [ ] Outbox pattern for reliable event delivery
- [ ] Saga pattern for distributed transactions

---

## v4.0 — Authentication & Authorization

Goal: Secure multi-user access with Keycloak.

- [ ] Authentication (OpenID Connect / Keycloak)
- [ ] Authorization (role-based access)
- [ ] User-scoped data (transactions belong to a user)
- [ ] Keycloak deployment on K8s (shared infra namespace)

## v5.0 — AI Features

Goal: AI-assisted transaction creation via user input.

- [ ] AI integration (Ollama on RTX 5080)
- [ ] Abstract AI service interface (swappable provider)
- [ ] Details TBD

## v6.0 — Observability & Hardening

Goal: Production-grade monitoring and logging.

- [ ] Monitoring: Prometheus + Grafana
- [ ] Centralized logging: Loki
- [ ] Distributed tracing
- [ ] Production CI/CD hardening
