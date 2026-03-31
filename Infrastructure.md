# Infrastructure

## Overview

The infrastructure runs on a **K3s cluster** (lightweight Kubernetes) on a **Raspberry Pi**. Deployments are managed via **Flux CD** (GitOps) and traffic is routed through **Traefik** (K3s built-in ingress controller) with a **Cloudflare Tunnel** for external access.

## Kubernetes Architecture

### Namespaces

| Namespace | Purpose |
|-----------|---------|
| `choam-dev` | Development environment |
| `choam-prod` | Production environment |
| `flux-system` | Flux CD controllers |

### Manifest Structure

```
deploy/k8s/
├── base/                          # Shared base manifests
│   ├── kustomization.yaml
│   ├── postgres.yaml              # StatefulSet + Service + PVC
│   ├── api.yaml                   # Deployment + Service
│   └── web.yaml                   # Deployment + Service
├── overlays/
│   ├── dev/                       # Dev-specific patches
│   │   ├── kustomization.yaml     # Namespace, images, configmap
│   │   ├── ingress.yaml           # Traefik IngressRoute
│   │   └── middleware.yaml        # Traefik middlewares
│   └── prod/                      # Prod-specific patches
│       ├── kustomization.yaml
│       ├── ingress.yaml
│       └── middleware.yaml
└── flux/                          # Flux CD sync config
    ├── gotk-components.yaml       # Flux controllers
    ├── gotk-sync.yaml             # GitRepository + Kustomization
    └── kustomization.yaml
```

### Base Resources

#### PostgreSQL (StatefulSet)

| Property | Value |
|----------|-------|
| Image | `postgres:16-alpine` |
| Port | 5432 |
| Storage | 5Gi PVC (`postgres-data`) |
| Memory | 256Mi request / 512Mi limit |
| CPU | 100m request / 500m limit |
| Probes | `pg_isready` readiness + liveness |
| Credentials | From `postgres-credentials` Secret |

#### API (Deployment)

| Property | Value |
|----------|-------|
| Image | `ghcr.io/dreyssechris/choam-api` |
| Port | 8080 |
| Replicas | 1 |
| Memory | 128Mi request / 256Mi limit |
| CPU | 100m request / 500m limit |
| ImagePullSecrets | `ghcr-credentials` |

**Probes:**
- **Startup:** `/health` — 30 retries, 5s period (allows time for DB migrations)
- **Readiness:** `/health` — 10s period
- **Liveness:** `/health` — 30s period

**Environment:**
- `ASPNETCORE_ENVIRONMENT` — from ConfigMap (Development/Production)
- `ASPNETCORE_URLS` — `http://+:8080`
- `ConnectionStrings__DefaultConnection` — from `app-secrets` Secret

#### Web (Deployment)

| Property | Value |
|----------|-------|
| Image | `ghcr.io/dreyssechris/choam-web` |
| Port | 80 |
| Replicas | 1 |
| Memory | 32Mi request / 64Mi limit |
| CPU | 50m request / 200m limit |
| Readiness | `/health` — 5s initial delay, 10s period |
| ImagePullSecrets | `ghcr-credentials` |

### Kustomize Overlays

Overlays customize the base for each environment:

**Dev overlay** (`overlays/dev/kustomization.yaml`):
- Sets namespace to `choam-dev`
- Generates ConfigMap with `ASPNETCORE_ENVIRONMENT=Development`
- Patches image tags to `sha-<commit>` (updated by CI/CD)
- Includes ingress and middleware resources

**Prod overlay** (`overlays/prod/kustomization.yaml`):
- Sets namespace to `choam-prod`
- Generates ConfigMap with `ASPNETCORE_ENVIRONMENT=Production`
- Patches image tags to `v<version>` (updated by CI/CD on git tags)
- Includes ingress and middleware resources

## Traefik Ingress

Traefik is built into K3s and serves as the ingress controller.

### Routing Rules

**Dev** (`choam-dev.chrispicloud.dev`):

| Path | Target | Description |
|------|--------|-------------|
| `/api` | `api:8080` | Backend API |
| `/scalar` | `api:8080` | API docs |
| `/openapi` | `api:8080` | OpenAPI spec |
| `/` | `web:80` | Frontend SPA |

**Prod** (`choam.chrispicloud.dev`):

| Path | Target | Description |
|------|--------|-------------|
| `/api` | `api:8080` | Backend API |
| `/` | `web:80` | Frontend SPA |

Subdomain-based routing — no prefix stripping middleware needed.

### Middlewares

- **strip-prefix:** Removes `/choam` from the request path before forwarding. The API and SPA both serve from root internally.

## Cloudflare Caching

Cloudflare caches static assets (JS, CSS, images) at the edge. The nginx config in the web container sets `Cache-Control: public, max-age=31536000, immutable` for static assets — Cloudflare respects this and caches aggressively.

**Important:** When static assets change without a URL change (e.g., replacing icon files with the same filename), the Cloudflare cache must be purged manually:

1. Cloudflare Dashboard → `chrispicloud.dev` → **Caching** → **Configuration**
2. **Purge Cache** → **Custom Purge**
3. Enter the full URL(s) of the affected file(s)

This does not apply to hashed assets (e.g., `index-a1b2c3.js`) — those have unique URLs per build and are never stale.

---

## Cloudflare Tunnel

### How It Works

```
Internet → Cloudflare Edge → Tunnel → Raspberry Pi → Traefik → K8s Services
```

- No port forwarding on the router needed
- No dynamic DNS needed
- TLS termination at Cloudflare edge
- Zero Trust Access for SSH

### Domains

| Domain | Purpose |
|--------|---------|
| `dev.chrispicloud.dev` | Development environment |
| `chrispicloud.dev` | Production environment |
| `ssh.chrispicloud.dev` | SSH access via Cloudflare Access |

### Tunnel Config

```yaml
tunnel: <tunnel-id>
credentials-file: /home/<user>/.cloudflared/<tunnel-id>.json

ingress:
  - hostname: dev.chrispicloud.dev
    service: http://localhost:80
  - hostname: chrispicloud.dev
    service: http://localhost:80
  - hostname: ssh.chrispicloud.dev
    service: ssh://localhost:22
  - service: http_status:404
```

## Flux CD (GitOps)

### How It Works

1. Flux monitors the `choam` git repo (branch: main)
2. When K8s manifests change (e.g., new image tag in `kustomization.yaml`), Flux detects the diff
3. Flux applies the changes to the K3s cluster
4. Resources not present in git are pruned (if `prune: true`)

### Configuration

**GitRepository Source:**
```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: flux-system
spec:
  url: ssh://git@github.com/dreyssechris/choam
  ref:
    branch: main
  interval: 1m
  secretRef:
    name: flux-system  # SSH deploy key
```

**Flux Kustomization** (for syncing):
```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: flux-system
spec:
  sourceRef:
    kind: GitRepository
    name: flux-system
  path: ./deploy/k8s/flux
  interval: 10m
  prune: true
```

### Sync Flow

```
CI pushes new image tag to kustomization.yaml → git push
        │
        ▼ (within 1 minute)
Flux detects change in GitRepository
        │
        ▼
Flux applies Kustomization (renders kustomize overlays)
        │
        ▼
K3s pulls new images and restarts pods
```

## Docker Compose (Local Development)

For local development, Docker Compose is still available:

```
deploy/compose/
├── compose.base.yml           # Core services: db, api, web, pgadmin
├── compose.local.yml          # Local dev: ports, volumes, hot reload
├── compose.remote-dev.yml     # Remote dev on Pi (legacy)
└── compose.debug.yml          # Backend debug target
```

### Running Locally

```bash
docker compose -f deploy/compose/compose.base.yml -f deploy/compose/compose.local.yml up --build
```

| Service | URL |
|---------|-----|
| Frontend (Vite) | http://localhost:5173/ |
| Backend (API) | http://localhost:8080 |
| Scalar API Docs | http://localhost:8080/scalar/v1 |
| pgAdmin | http://localhost:8081 |
| PostgreSQL | localhost:5433 |

## Secrets Management

Secrets are created manually on the cluster (not stored in git):

```bash
# GHCR pull credentials
kubectl create secret docker-registry ghcr-credentials \
  --docker-server=ghcr.io \
  --docker-username=<github-user> \
  --docker-password=<github-pat> \
  -n choam-dev

# PostgreSQL credentials
kubectl create secret generic postgres-credentials \
  --from-literal=POSTGRES_USER=ft_dbadmin \
  --from-literal=POSTGRES_PASSWORD=<password> \
  --from-literal=POSTGRES_DB=financedb_dev \
  -n choam-dev

# App secrets (connection string)
kubectl create secret generic app-secrets \
  --from-literal=ConnectionStrings__DefaultConnection="Host=postgres;Port=5432;..." \
  -n choam-dev
```

## Adding a New Service (Infrastructure Checklist)

1. **Dockerfile** — Create with multi-stage build (dev, build, prod)
2. **base/new-service.yaml** — K8s Deployment + Service
3. **base/kustomization.yaml** — Add new resource
4. **overlays/dev/kustomization.yaml** — Add image tag patch
5. **overlays/dev/ingress.yaml** — Add Traefik route if needed
6. **CI/CD workflows** — Add build+push step for new image
7. **overlays/prod/** — Mirror dev changes for production
