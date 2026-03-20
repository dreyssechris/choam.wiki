# Development Guide

## Coding Conventions & Patterns

### General

- **Language in code:** English (variables, comments, commit messages)
- **Language in wiki:** English
- **Versioning:** Semantic Versioning (backend: v0.1.0, frontend: v0.2.0)
- **SDK pinning:** .NET SDK version is pinned in `global.json`

### Git Workflow

- **Branch strategy:** `main` (stable, auto-deploys) ← `feature/*`
- **Commit messages:** English, short, imperative ("Add transaction filter", not "Added...")
- **Commit format:** Conventional commits recommended (`feat:`, `fix:`, `chore:`, `docs:`)
- **Merges:** Feature → main via Pull Request (CI checks must pass)
- **Releases:** Git tags (`v*`) trigger production deployment

### Backend Conventions (.NET / C#)

#### Project Structure (Clean Architecture)

```
Domain/          → Entities, Enums, Repository Interfaces (zero dependencies)
Application/     → Services, DTOs, DI Registration (depends on Domain)
Infrastructure/  → EF Core DbContext, Repositories, Migrations (depends on Domain)
Presentation/    → Controllers, Middleware, Program.cs (depends on Application + Infrastructure)
```

#### Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Controller | `{Entity}Controller` | `TransactionController` |
| DTOs | `{Entity}ReadDto`, `{Entity}CreateDto` | `TransactionReadDto` |
| Services | `I{Name}Service` + `{Name}Service` | `ITransactionService` |
| Repositories | `I{Entity}Repository` + `{Entity}Repository` | `ITransactionRepository` |
| Migrations | Descriptive name | `InitialCreate`, `AddTransactionIndexes` |

#### Patterns

- **DTOs vs. Entities:** API never returns EF Core entities directly. Always use DTOs.
- **Repository Pattern:** Interfaces in Domain, implementations in Infrastructure.
- **Dependency Injection:** Services and repositories registered as `Scoped`.
- **Layer DI:** Each layer has a `DependencyInjection.cs` with `Add{Layer}()` extension method.
- **Enum serialization:** As strings (not integers) via `JsonStringEnumConverter`.
- **Migrations:** Automatically applied on startup (`db.Database.Migrate()`).
- **Connection strings:** Via environment variables, never in appsettings.json.
- **Exception handling:** Domain exceptions mapped to HTTP status codes via `ExceptionHandlingMiddleware`.
- **Health checks:** `/health` endpoint for K8s probes.

#### Adding a New Endpoint

1. Entity in `Domain/Entities/`
2. Repository interface in `Domain/Interfaces/`
3. Repository implementation in `Infrastructure/Repositories/`
4. Entity configuration in `Infrastructure/Data/Configurations/`
5. `DbSet<>` in `AppDbContext`
6. Migration: `dotnet ef migrations add <Name>`
7. DTOs in `Application/Dtos/`
8. Service interface + implementation in `Application/Services/`
9. Register service in `Application/DependencyInjection.cs`
10. Controller in `Presentation/Controllers/`

### Frontend Conventions (Vue 3 / TypeScript)

#### Project Structure

```
contracts/     → TypeScript interfaces and types
api/           → REST client services (no state)
composables/   → Vue Query composables (server state)
pages/         → Page components (composition)
layouts/       → Layout shells
components/    → Reusable UI components (props/emits-based)
styles/        → SCSS stylesheets
```

#### Naming

| Element | Convention | Example |
|---------|-----------|---------|
| Files (utilities) | camelCase | `http.ts` |
| Files (components) | PascalCase | `TransactionList.vue` |
| Composables | `use{Entity}` | `useTransactions` |
| API services | `{entity}Service` | `transactionService` |
| Types | PascalCase | `Transaction`, `TransactionCreate` |

#### Patterns

- **Separation of concerns:** Components never make API calls. Data flows through composables and props.
- **Vue Query:** All server state via `@tanstack/vue-query`
  - `useQuery` for reading data
  - `useMutation` for writing data
  - Cache invalidation after mutations (`queryClient.invalidateQueries`)
- **Optimistic updates:** For delete operations (immediate UI feedback, rollback on error).
- **Quasar components:** Use Quasar UI components (QTable, QDialog, QBtn, etc.) for consistent Material Design.
- **Dark mode:** Enabled by default via Quasar plugin.
- **Currency:** `Intl.NumberFormat` with EUR.
- **Dates:** `date-fns` (no Moment.js).
- **Validation:** Zod schemas for form validation.

#### Adding a New Feature Page

1. Types in `contracts/`
2. API service in `api/`
3. Vue Query composable in `composables/`
4. Page in `pages/`
5. Components in `components/`
6. Route in `router/index.ts`
7. Backend endpoints (if needed)

### Docker Conventions

- **Multi-stage builds:** Each service has `dev`, `build`, and `prod` stages.
- **Layer caching:** Dependencies first (restore/npm ci), then source code.
- **Base images:** Alpine variants preferred (smaller footprint).
- **ARM64:** All production images built for `linux/arm64`.

### Environment Variables

| Layer | Convention | Example |
|-------|-----------|---------|
| Backend | ASP.NET Core standard | `ConnectionStrings__DefaultConnection` |
| Frontend | Vite `VITE_` prefix | `VITE_API_BASE_URL` |
| Secrets | `.env` files or K8s Secrets | Never in code or git |

## Development Workflow

### New Feature

```bash
# 1. Create feature branch
git checkout main
git pull
git checkout -b feature/my-feature

# 2. Develop locally
docker compose -f deploy/compose/compose.base.yml -f deploy/compose/compose.local.yml up --build

# 3. Commit changes
git add <files>
git commit -m "feat: add my-feature"

# 4. Push and create PR
git push -u origin feature/my-feature
gh pr create --base main

# 5. After review: merge to main → CI builds → Flux deploys to dev
```

### Release to Production

```bash
# Tag a version (triggers cd-prod.yml)
git tag v0.3.0
git push origin v0.3.0
```

## Debugging

| What | How |
|------|-----|
| Backend logs | `docker compose logs -f api` or `kubectl logs -f deploy/api -n financetracker-dev` |
| Frontend logs | Browser DevTools Console |
| DB inspection | pgAdmin at localhost:8081 |
| API testing | Scalar UI at localhost:8080/scalar/v1 |
| Vue state | Vue DevTools browser extension |
| Query cache | TanStack Query DevTools (built-in) |
| Network | Browser DevTools Network Tab |
| K8s status | `kubectl get pods -n financetracker-dev` |
| K8s logs | `kubectl logs -f <pod> -n financetracker-dev` |
| Flux status | `flux get kustomizations` |
