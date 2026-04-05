# Authentication & Authorization

## Overview

CHOAM uses **Keycloak** as a central identity provider with **OpenID Connect (OIDC)** for authentication and **role-based access control (RBAC)** for authorization. Keycloak runs as a shared platform service on the K3s cluster, enabling **Single Sign-On (SSO)** across all current and future applications on `chrispicloud.dev`.

## Complete Authentication Flow

```
 ┌─────────┐          ┌──────────────┐          ┌──────────────┐          ┌──────────────┐
 │ Browser │          │  Frontend    │          │   Keycloak   │          │   Backend    │
 │         │          │  (Vue SPA)   │          │   (OIDC IdP) │          │  (ASP.NET)   │
 └────┬────┘          └──────┬───────┘          └──────┬───────┘          └──────┬───────┘
      │                      │                         │                         │
      │  1. Open app         │                         │                         │
      │─────────────────────>│                         │                         │
      │                      │                         │                         │
      │               2. Router Guard:                 │                         │
      │                  token in localStorage?        │                         │
      │                  NO → call login()             │                         │
      │                      │                         │                         │
      │  3. Redirect (302)   │                         │                         │
      │<─────────────────────│                         │                         │
      │                      │                         │                         │
      │  4. GET auth.chrispicloud.dev/realms/choam/    │                         │
      │     protocol/openid-connect/auth               │                         │
      │     ?client_id=choam-web                       │                         │
      │     &redirect_uri=.../auth/callback            │                         │
      │     &response_type=code                        │                         │
      │     &code_challenge=<PKCE>                     │                         │
      │────────────────────────────────────────────────>│                         │
      │                                                │                         │
      │  5. Keycloak Login Page                        │                         │
      │<───────────────────────────────────────────────│                         │
      │                                                │                         │
      │  6. User enters credentials                    │                         │
      │────────────────────────────────────────────────>│                         │
      │                                                │                         │
      │  7. Redirect to /auth/callback?code=abc123     │                         │
      │<───────────────────────────────────────────────│                         │
      │                                                │                         │
      │  8. Load callback route  │                     │                         │
      │─────────────────────────>│                     │                         │
      │                          │                     │                         │
      │               9. signinRedirectCallback()      │                         │
      │                  Exchange code for tokens      │                         │
      │                          │  POST /token        │                         │
      │                          │  code + PKCE verify │                         │
      │                          │────────────────────>│                         │
      │                          │                     │                         │
      │                          │  Access Token (JWT) │                         │
      │                          │  + Refresh Token    │                         │
      │                          │  + ID Token         │                         │
      │                          │<────────────────────│                         │
      │                          │                     │                         │
      │              10. Store tokens in localStorage  │                         │
      │                  Redirect to /                 │                         │
      │                          │                     │                         │
      │  11. Ledger page loads   │                     │                         │
      │<─────────────────────────│                     │                         │
      │                          │                     │                         │
      │              12. GET /api/transactions         │                         │
      │                  Authorization: Bearer <JWT>   │                         │
      │                          │─────────────────────────────────────────────>│
      │                          │                     │                        │
      │                          │              13. Validate JWT:               │
      │                          │                  - Signature (Keycloak       │
      │                          │                    public key, cached)       │
      │                          │                  - Issuer = auth.chrispi...  │
      │                          │                  - Not expired               │
      │                          │                  - Read sub, roles claims    │
      │                          │                     │                        │
      │                          │              14. UserProvisioningMiddleware: │
      │                          │                  User in DB? NO →            │
      │                          │                  Create AppUser +            │
      │                          │                  "Uncategorized" category    │
      │                          │                     │                        │
      │                          │              15. Controller:                │
      │                          │                  ICurrentUserService.UserId  │
      │                          │                  = sub from JWT              │
      │                          │                  → Query WHERE UserId = sub  │
      │                          │                     │                        │
      │                          │                  200 OK + JSON              │
      │                          │<─────────────────────────────────────────────│
      │                          │                     │                         │
      │  16. Render transactions │                     │                         │
      │<─────────────────────────│                     │                         │
      │                          │                     │                         │
      │         ─ ─ ─ ─ ─  Later (token expires) ─ ─ ─ ─ ─                     │
      │                          │                     │                         │
      │              17. automaticSilentRenew          │                         │
      │                  POST /token (refresh_token)   │                         │
      │                          │────────────────────>│                         │
      │                          │  New Access Token   │                         │
      │                          │<────────────────────│                         │
      │                          │                     │                         │
```

### Flow Summary

| Step | Component | Action |
|------|-----------|--------|
| 1–2 | Frontend (Router Guard) | Check localStorage for valid token |
| 3–4 | Browser → Keycloak | Redirect to Keycloak login with PKCE challenge |
| 5–6 | Keycloak | User authenticates (username + password) |
| 7–9 | Keycloak → Frontend | Authorization code exchanged for JWT tokens |
| 10 | Frontend (useAuth) | Tokens stored in localStorage, user state updated |
| 11–12 | Frontend (http.ts) | API call with `Authorization: Bearer <token>` header |
| 13 | Backend (JwtBearer) | JWT signature + issuer + expiry validated (no Keycloak call) |
| 14 | Backend (UserProvisioning) | First login: create AppUser + default category in DB |
| 15 | Backend (Controller/Service) | Query scoped to `UserId` from JWT `sub` claim |
| 17 | Frontend (oidc-client-ts) | Silent token refresh via refresh token before expiry |

### Why Keycloak (Not ASP.NET Core Identity)

- **SSO**: One login for all apps (CHOAM, Chat, Analytics, future AI service)
- **Central user management**: Admin UI for creating users, resetting passwords, managing roles
- **Standard protocol**: OIDC/OAuth2 — any framework can integrate
- **Security features**: Brute-force protection, 2FA, session management out of the box
- **Portability**: Same architecture can be replicated on other K8s clusters

## Keycloak Deployment

### Infrastructure

| Component | Details |
|-----------|---------|
| Image | `quay.io/keycloak/keycloak:26.0` |
| Namespace | `keycloak` |
| Database | Dedicated PostgreSQL 16 StatefulSet (1Gi PVC) |
| URL | `https://auth.chrispicloud.dev` |
| Ingress | Traefik via Cloudflare Tunnel (`localhost:80`) |
| Health endpoints | Port 9000 (`/health/ready`, `/health/live`, `/health/started`) |
| Heap | 128–384 MB (`JAVA_OPTS_KC_HEAP`) |
| First start | ~3–4 minutes on Raspberry Pi (Quarkus augmentation + server startup) |

### K8s Manifests

Located in `homelab/deploy/k8s/platform/keycloak/`:

| File | Purpose |
|------|---------|
| `kustomization.yaml` | Binds all Keycloak resources |
| `postgres.yaml` | PostgreSQL StatefulSet + headless Service |
| `keycloak.yaml` | Keycloak Deployment with env vars and probes |
| `service.yaml` | ClusterIP Service on port 8080 |
| `ingress.yaml` | Ingress for `auth.chrispicloud.dev` |

### Key Environment Variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `KC_DB` | `postgres` | Database type |
| `KC_DB_URL` | `jdbc:postgresql://keycloak-postgres:5432/keycloak` | DB connection |
| `KC_HOSTNAME` | `https://auth.chrispicloud.dev` | External URL (must include `https://` to prevent mixed content) |
| `KC_PROXY_HEADERS` | `xforwarded` | Trust X-Forwarded headers from Traefik |
| `KC_HTTP_ENABLED` | `true` | Allow HTTP internally (TLS terminated at Cloudflare) |
| `KC_HEALTH_ENABLED` | `true` | Enable health endpoints on port 9000 (required for K8s probes) |
| `JAVA_OPTS_KC_HEAP` | `-Xms128m -Xmx384m` | Memory tuning for Raspberry Pi |

### Secrets

Created via `homelab/scripts/create-secrets.sh` (interactive, not stored in git):

```bash
# Keycloak PostgreSQL
kubectl -n keycloak create secret generic keycloak-postgres-credentials \
  --from-literal=POSTGRES_USER=keycloak \
  --from-literal=POSTGRES_PASSWORD=<password> \
  --from-literal=POSTGRES_DB=keycloak

# Keycloak Admin
kubectl -n keycloak create secret generic keycloak-admin-credentials \
  --from-literal=KEYCLOAK_ADMIN=admin \
  --from-literal=KEYCLOAK_ADMIN_PASSWORD=<password>
```

### Cloudflare Tunnel

Add public hostname in Zero Trust → Networks → Tunnels → financetracker-tunnel:
- Subdomain: `auth`, Domain: `chrispicloud.dev`
- Service: `http://localhost:80` (Traefik routes via Ingress)

## Realm Configuration

### Realm: `choam`

Created manually in Keycloak Admin Console (`auth.chrispicloud.dev`).

### Client: `choam-web`

| Setting | Value | Reason |
|---------|-------|--------|
| Client type | OpenID Connect | Standard protocol for SPAs |
| Client authentication | Off | Public client — SPAs cannot store secrets, uses PKCE instead |
| Authorization | Off | We use simple role checks in the backend, not Keycloak's fine-grained authorization |
| Standard flow | On | Authorization Code Flow — the secure standard for SPAs |
| Direct access grants | Off | Username/password via API — insecure for SPAs |
| Root URL | `https://choam.chrispicloud.dev` | App base URL |
| Valid redirect URIs | `https://choam.chrispicloud.dev/*`, `https://choam-dev.chrispicloud.dev/*`, `http://localhost:5173/*` | Prod, Dev, Local development |
| Valid post logout redirect URIs | Same as redirect URIs | Where to redirect after logout |
| Web origins | Same as redirect URIs | Allowed CORS origins for token requests |

### Roles

| Role | Name | Description | Permissions |
|------|------|-------------|-------------|
| Admin | `director` | Full access (Dune: CHOAM Director) | View all users' ledgers, manage users |
| Normal user | `agent` | Standard access (Dune: CHOAM Agent) | Manage own ledger only |

Roles are **realm roles** (not client roles), assigned directly to users via Role mapping.

### Role Mapper

To include roles in the JWT access token:

1. Clients → `choam-web` → Client scopes → `choam-web-dedicated`
2. Add mapper → By configuration → **User Realm Role**
3. Name: `realm roles`, Token Claim Name: `roles`
4. Add to ID token: On, Add to access token: On, Add to userinfo: On

Without this mapper, roles would not appear in the JWT and the backend could not authorize requests.

### Users

Users are created manually in Keycloak Admin Console:

1. Users → Add user → Fill in username, email, first/last name
2. Email verified: On
3. Required user actions: (leave empty)
4. Credentials tab → Set password → Temporary: Off
5. Role mapping tab → Assign role → Filter by realm roles → Select `director` or `agent`

## Token Structure

The JWT access token issued by Keycloak contains (among others):

```json
{
  "sub": "165795d2-b198-4aeb-8bbc-76094483087f",
  "preferred_username": "director",
  "email": "user@example.com",
  "given_name": "Chris",
  "family_name": "Dreysse",
  "roles": ["director", "offline_access", "default-roles-choam", "uma_authorization"],
  "iss": "https://auth.chrispicloud.dev/realms/choam",
  "aud": "account",
  "azp": "choam-web",
  "exp": 1711900000
}
```

> **Note:** Keycloak sets `aud: "account"` by default (not the client ID). The backend disables audience validation (`ValidateAudience = false`) since issuer validation (`iss`) is sufficient with a single backend. The `azp` (authorized party) identifies the client that requested the token.

## Backend Integration

The CHOAM API (ASP.NET Core 10) validates JWTs without contacting Keycloak at runtime.

### JWT Validation (`Program.cs`)

```csharp
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://auth.chrispicloud.dev/realms/choam";
        options.MapInboundClaims = false;  // Keep JWT claims as-is (sub, email, roles)
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = false,      // Keycloak sets aud="account", not client ID
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            RoleClaimType = "roles"
        };
    });
```

- **`MapInboundClaims = false`**: Prevents ASP.NET from remapping JWT claims to legacy XML URIs (e.g. `sub` → `http://schemas.xmlsoap.org/...`). Without this, `User.FindFirst("sub")` returns null.
- **`ValidateAudience = false`**: Keycloak sets `aud: "account"`, not the client ID. With a single backend, issuer validation is sufficient.
- On startup, the middleware fetches Keycloak's public key from the OIDC discovery endpoint and caches it.

### Middleware Pipeline

```
Request → ForwardedHeaders → ExceptionHandling → Authentication → Authorization → UserProvisioning → Controllers
```

### User Provisioning (`UserProvisioningMiddleware`)

Runs after authentication on every request. Checks if the authenticated user exists in the CHOAM database — if not, creates an `AppUser` record and a default "Uncategorized" category:

```csharp
var userId = context.User.FindFirst("sub")?.Value;
var existing = await userRepo.GetByIdAsync(userId);
if (existing is null)
{
    await userRepo.AddAsync(new AppUser { Id = userId, UserName = ..., Email = ... });
    await categoryRepo.AddAsync(new Category { Name = "Uncategorized", UserId = userId });
    await userRepo.SaveChangesAsync();
}
```

This means users are managed in Keycloak (admin creates accounts) but automatically provisioned in the CHOAM database on first login.

### CurrentUserService (`ICurrentUserService`)

Reads claims from the JWT on the current `HttpContext`:

| Property | JWT Claim | Description |
|----------|-----------|-------------|
| `UserId` | `sub` | Keycloak UUID, used as PK/FK |
| `UserName` | `preferred_username` | Display name |
| `Roles` | `roles` | Realm roles array |
| `IsDirector` | — | `roles.Contains("director")` |

Registered as `Scoped`, injected into Application layer services to scope all queries to the current user.

### Controller Authorization

Both controllers have `[Authorize]` — unauthenticated requests get 401. The health endpoint (`/health`) is unauthenticated.

## Frontend Integration

The frontend uses `oidc-client-ts` to handle the OIDC flow. No custom login form — Keycloak handles the UI.

### Files

| File | Purpose |
|------|---------|
| `auth/authService.ts` | `UserManager` configuration (authority, client ID, redirect URIs) |
| `auth/useAuth.ts` | Vue composable — reactive auth state, login/logout/token functions |
| `pages/AuthCallbackPage.vue` | Handles Keycloak redirect, exchanges code for tokens |
| `router/index.ts` | Auth guard (`beforeEach`) + `/auth/callback` route |
| `api/http.ts` | Injects `Authorization: Bearer <token>` on every API call |

### Auth Service (`authService.ts`)

Configures the `UserManager` from `oidc-client-ts`:

```typescript
export const userManager = new UserManager({
  authority: 'https://auth.chrispicloud.dev/realms/choam',
  client_id: 'choam-web',
  redirect_uri: `${window.location.origin}/auth/callback`,
  response_type: 'code',               // Authorization Code Flow
  scope: 'openid profile email',
  automaticSilentRenew: true,           // Refresh token before expiry
  userStore: new WebStorageStateStore({ store: localStorage }),  // Persist across tabs/reloads
})
```

### Auth Composable (`useAuth.ts`)

Provides reactive auth state to all Vue components:

- `user` — current OIDC user (ref, readonly)
- `isAuthenticated()` — token exists and not expired
- `login()` → `userManager.signinRedirect()`
- `logout()` → `userManager.signoutRedirect()`
- `getAccessToken()` — current access token for Bearer header
- `userName()` — `preferred_username` from JWT
- `roles()` / `isDirector()` — role checks from JWT claims

Events keep the state in sync: `userLoaded`, `userUnloaded`, `accessTokenExpired`.

### Router Guard

```typescript
router.beforeEach((to) => {
  if (to.name === 'auth-callback') return true   // Don't guard the callback itself
  const { isAuthenticated, login } = useAuth()
  if (!isAuthenticated()) { login(); return false }
  return true
})
```

Every route except `/auth/callback` requires authentication. Unauthenticated users are redirected to Keycloak.

### Bearer Token Injection (`http.ts`)

Every API call reads the current access token and adds it as header:

```typescript
const { getAccessToken } = useAuth()
const token = getAccessToken()
headers: { Authorization: `Bearer ${token}` }
```

The token is fetched fresh on each call (not cached), so silently refreshed tokens are always used.

## Local Development

Local development authenticates against the **production Keycloak instance** (`auth.chrispicloud.dev`) — there is no local Keycloak container. This works because:

1. The frontend's `authService.ts` uses `window.location.origin` for redirect URIs, so on localhost it automatically becomes `http://localhost:5173/auth/callback`
2. The Keycloak client `choam-web` has `http://localhost:5173/*` registered as a valid redirect URI and web origin
3. The backend's JWT middleware fetches and caches Keycloak's public signing key on startup via the OIDC discovery endpoint

**Requirement:** The Raspberry Pi with Keycloak must be running and reachable via Cloudflare Tunnel. Without it, local login is not possible.

For full details on the local auth setup (environment overrides, prerequisites), see [[Getting Started#Authentication in Local Development]].

## Replicating This Setup

To set up the same auth system on a different K8s cluster:

1. **Deploy Keycloak**: Apply the manifests from `homelab/deploy/k8s/platform/keycloak/`
2. **Create secrets**: Run `create-secrets.sh` or create manually with `kubectl`
3. **Configure DNS**: Add public hostname pointing to the Keycloak service
4. **Create realm**: Name it `choam` (or your app name)
5. **Create client**: OpenID Connect, public, Standard flow only
6. **Configure redirect URIs**: Add all environments (prod, dev, local)
7. **Create roles**: `director` (admin) and `agent` (normal user)
8. **Add role mapper**: User Realm Role → claim name `roles` → add to access token
9. **Create users**: Assign roles via Role mapping
10. **Configure backend**: Add JWT Bearer validation pointing to the Keycloak realm URL
11. **Configure frontend**: Use OIDC client library with Keycloak endpoints

### Key URLs (OIDC Discovery)

All OIDC endpoints are discoverable via:
```
https://auth.chrispicloud.dev/realms/choam/.well-known/openid-configuration
```

This returns the authorization endpoint, token endpoint, userinfo endpoint, JWKS URI, and supported scopes/flows.
