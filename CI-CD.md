# CI/CD

## Overview

The CI/CD pipeline uses **GitHub Actions** for building, testing, and pushing container images, combined with **Flux CD** for GitOps-based deployment to the K3s cluster. Images are built for **ARM64** (Raspberry Pi) using Docker buildx with QEMU emulation.

## Pipeline Architecture

```
                    ┌─────────────────┐
                    │   Pull Request  │
                    │    to main      │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    ci.yml       │
                    │  Lint + Build   │
                    └─────────────────┘

                    ┌─────────────────┐
                    │  Push to main   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   cd-dev.yml    │
                    │ Build ARM64     │
                    │ Push to GHCR    │
                    │ Update dev      │
                    │ kustomization   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    Flux CD      │
                    │  Detects change │
                    │  Applies to K3s │
                    └─────────────────┘

                    ┌─────────────────┐
                    │  Git tag (v*)   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │  cd-prod.yml    │
                    │ Build ARM64     │
                    │ Push to GHCR    │
                    │ Update prod     │
                    │ kustomization   │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │    Flux CD      │
                    │  Applies to K3s │
                    └─────────────────┘
```

## Workflows

### CI (`ci.yml`)

**Trigger:** Pull request to `main`

**Jobs:**

| Job | Steps |
|-----|-------|
| `lint-frontend` | Setup Node 20 → `npm ci` → `npm run lint` → `npx vue-tsc --noEmit` |
| `build-backend` | Setup .NET 10.0 → `dotnet restore` → `dotnet build --configuration Release` |

Both jobs run in parallel. Dependencies are cached for performance.

### CD Dev (`cd-dev.yml`)

**Trigger:** Push to `main`

**Job: build-and-push**

| Step | Description |
|------|------------|
| Checkout | Clone repository |
| Setup QEMU | Enable ARM64 emulation for cross-compilation |
| Setup buildx | Docker buildx for multi-platform builds |
| GHCR Login | `docker login ghcr.io` with `GITHUB_TOKEN` |
| Build API | Build `prod` target → push `ghcr.io/dreyssechris/finance-tracker-api:dev` and `:sha-<commit>` |
| Build Web | Build `prod` target → push `ghcr.io/dreyssechris/finance-tracker-web:dev` and `:sha-<commit>` |
| Update manifests | `sed` to update `newTag` in `deploy/k8s/overlays/dev/kustomization.yaml` |
| Commit & push | Commit manifest changes as `github-actions[bot]` |

### CD Prod (`cd-prod.yml`)

**Trigger:** Git tag push matching `v*` (e.g., `v0.2.0`)

**Job: build-and-push**

Same as CD Dev, except:
- Version extracted from git tag (strips `v` prefix)
- Images tagged with version and `latest` (e.g., `:0.2.0`, `:latest`)
- Updates `deploy/k8s/overlays/prod/kustomization.yaml`

## Image Registry

**Registry:** GitHub Container Registry (ghcr.io)

| Image | Dev Tag | Prod Tag |
|-------|---------|----------|
| `ghcr.io/dreyssechris/finance-tracker-api` | `:dev`, `:sha-<commit>` | `:v<version>`, `:latest` |
| `ghcr.io/dreyssechris/finance-tracker-web` | `:dev`, `:sha-<commit>` | `:v<version>`, `:latest` |

All images are built for **linux/arm64** (Raspberry Pi native architecture).

## GitOps Deployment (Flux CD)

After CI/CD updates the kustomization.yaml and pushes to `main`:

1. **Flux GitRepository** polls the repo every 1 minute
2. Flux detects the changed `kustomization.yaml` (new image tag)
3. **Flux Kustomization** renders the overlay and applies to K3s
4. K3s pulls the new images from GHCR and restarts pods
5. Startup/readiness probes ensure healthy rollout

No SSH access to the Pi is needed for deployments — everything flows through git.

## Branching Strategy

| Branch | Purpose | Deployment |
|--------|---------|-----------|
| `main` | Stable, deployable code | Auto-deploy to dev (on push), prod (on tag) |
| `feature/*` | Feature branches | No deployment, CI checks on PR |

## How to Deploy

### Dev Deployment
```bash
# Merge feature branch to main → auto-deploy
git checkout main
git merge feature/my-feature
git push
# CI builds images → updates dev overlay → Flux deploys
```

### Prod Deployment
```bash
# Tag a release version
git tag v0.3.0
git push origin v0.3.0
# CI builds images → updates prod overlay → Flux deploys
```

## Adding a New Service to the Pipeline

1. Add build+push step in `cd-dev.yml`:
   ```yaml
   - name: Build and push new-service
     uses: docker/build-push-action@v6
     with:
       context: src/NewService
       file: src/NewService/Dockerfile
       target: prod
       platforms: linux/arm64
       push: true
       tags: |
         ghcr.io/dreyssechris/finance-tracker-newservice:dev
         ghcr.io/dreyssechris/finance-tracker-newservice:sha-${{ github.sha }}
   ```

2. Add image tag update in the manifest update step

3. Mirror changes in `cd-prod.yml`

4. Add K8s manifests (see [[Infrastructure]] checklist)

5. Add CI checks in `ci.yml` if the service has lint/build steps
