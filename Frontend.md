# Frontend — Finance Tracker Web

## Overview

The frontend is a **Vue 3 Single Page Application** built with **Quasar 2** (Material Design UI framework), **TypeScript**, and **Vite 7**. Server state is managed via **TanStack Vue Query**.

## Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| UI Framework | Vue | 3.5 |
| Component Library | Quasar | 2.17 |
| Language | TypeScript | 5.8 |
| Build Tool | Vite | 7.x |
| Routing | Vue Router | 4.5 |
| Server State | @tanstack/vue-query | 5.85 |
| Validation | Zod | 4.0 |
| Dates | date-fns | 4.1 |
| Icons | @quasar/extras (Material Icons) | — |
| Number Input | react-number-format | 5.4 |
| PWA | vite-plugin-pwa | 1.x |
| Styling | SCSS/Sass | — |
| App Version | — | 0.2.0 |

## Project Structure

```
src/financetracker-web/
├── src/
│   ├── main.ts                    # Entry point (Vue app + plugins)
│   ├── App.vue                    # Root component
│   ├── router/
│   │   └── index.ts               # Vue Router config
│   ├── api/
│   │   ├── http.ts                # Generic fetch wrapper
│   │   ├── categoryService.ts     # Category REST client
│   │   └── transactionService.ts  # Transaction REST client
│   ├── contracts/
│   │   ├── categories.ts          # Category TypeScript types
│   │   └── transactions.ts        # Transaction TypeScript types
│   ├── composables/
│   │   ├── useCategories.ts       # Vue Query composable for categories
│   │   ├── useTransactions.ts     # Vue Query composable for transactions
│   │   ├── useMonth.ts            # Month filter state composable
│   │   └── usePwaUpdate.ts        # PWA update notification (see [[PWA]])
│   ├── pages/
│   │   └── TransactionsPage.vue   # Main page (ledger view)
│   ├── layouts/
│   │   └── MainLayout.vue         # App layout shell
│   ├── components/
│   │   ├── TransactionList.vue    # Transaction table
│   │   ├── TransactionForm.vue    # Create/edit form
│   │   ├── TransactionDetails.vue # Detail view (read-only)
│   │   ├── CategorySelect.vue     # Category dropdown
│   │   ├── CategoryCreate.vue     # Inline category creation dialog
│   │   ├── Modal.vue              # Generic modal wrapper
│   │   └── MonthPicker.vue        # Month navigation
│   └── styles/                    # SCSS stylesheets
├── public/                        # Static assets
├── package.json
├── vite.config.ts
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
├── nginx.conf                     # Production nginx config
└── Dockerfile                     # Multi-stage build
```

## Architecture Layers

```
┌──────────────┐
│    Pages     │  Page logic, state composition, layout
├──────────────┤
│  Components  │  Presentation, events via emits, no API calls
├──────────────┤
│  Composables │  Vue Query wrappers, caching, mutations
├──────────────┤
│  API Layer   │  REST client services, HTTP abstraction
├──────────────┤
│  Contracts   │  TypeScript interfaces/types
└──────────────┘
```

### Data Flow

1. **Contracts** define TypeScript types (`Transaction`, `Category`, etc.)
2. **API Services** implement REST calls using the generic `http()` wrapper
3. **Composables** wrap API services in Vue Query (`useQuery`, `useMutation`) with caching
4. **Pages** compose composables and manage UI state (modals, filters)
5. **Components** receive data via props and fire events via emits

## Core Concepts

### HTTP Client (`api/http.ts`)

Generic fetch wrapper with TypeScript generics:

```typescript
const data = await http<Transaction[]>("/api/transactions");
const created = await http<Transaction>("/api/transactions", {
  method: "POST",
  body: JSON.stringify(payload),
});
```

- Base URL from `VITE_API_BASE_URL` (default: `http://localhost:5184`)
- Automatic `Content-Type: application/json` header
- Safe URL joining (avoids double slashes)
- Handles 204/205 no-content responses

### Vue Query Composables

**useTransactions:**
```typescript
const { list, byId, create, update, remove } = useTransactions();

// Query: load all transactions
const { data, isLoading } = list;

// Query: load single transaction
const { data: tx } = byId(id);

// Mutation: create new transaction
create.mutate(transactionData);

// Optimistic delete with rollback
remove.mutate(id);
```

**useCategories:**
```typescript
const { list, byId, create, update, remove } = useCategories();
```

**useMonth:**
```typescript
const { month, year, prev, next, filterTransactionByMonth, totalsByType } = useMonth();

// Filter transactions by current month
const filtered = filterTransactionByMonth(transactions);

// Calculate totals
const { income, expense, investment, net } = totalsByType(filtered);
```

### Optimistic Updates

Delete operations use optimistic updates:

1. Cancel pending queries
2. Remove entry from Vue Query cache immediately
3. On success: invalidate cache (triggers refetch)
4. On error: restore previous cache state (rollback)

### TypeScript Contracts

```typescript
// transactions.ts
type TransactionType = "Income" | "Expense" | "Investment";

interface Transaction {
  id: number;
  title: string;
  amount: number;
  description?: string;
  date: string;
  type: TransactionType;
  categoryId: number;
}

interface TransactionCreate {
  title: string;
  amount: number;
  description?: string;
  date: string;
  type: TransactionType;
  categoryId: number;
}

// categories.ts
interface Category {
  id: number;
  name: string;
}
```

## Routing

```typescript
// router/index.ts
const routes = [
  {
    path: "/",
    component: MainLayout,
    children: [
      { path: "", component: () => import("../pages/TransactionsPage.vue") }
    ]
  },
  { path: "/:pathMatch(.*)*", redirect: "/" }
];
```

- **Base Path:** `/financetracker/` (configured in `vite.config.ts` and router)
- **Single route:** `/` → TransactionsPage (currently the only page)
- **Catch-all:** Redirects unknown paths to `/`

## Vite Configuration

Key settings in `vite.config.ts`:

```typescript
export default defineConfig({
  base: "/financetracker/",
  plugins: [
    vue(),
    quasar({ sassVariables: "src/styles/quasar-variables.scss" })
  ],
  server: {
    port: 5173,
    proxy: {
      "/api": "http://api:8080",
    },
    hmr: {
      protocol: "wss",
      host: "dev.chrispicloud.dev",
      clientPort: 443,
      path: "/financetracker/hmr",
    },
  },
});
```

- **Proxy:** `/api` requests forwarded to the backend
- **HMR:** Hot Module Replacement over WSS through Cloudflare Tunnel
- **Allowed Hosts:** localhost, Docker hostnames, Pi IP, custom domains

## Quasar Setup

Quasar is configured as a Vite plugin in `main.ts`:

- **Dark Mode:** Enabled
- **Plugins:** Notify (toast notifications)
- **Icons:** Material Icons via `@quasar/extras`
- **Theming:** Custom SCSS variables in `src/styles/quasar-variables.scss`

## nginx Configuration (Production)

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;   # SPA fallback
    }

    # Gzip compression
    gzip on;
    gzip_types text/css application/json application/javascript;

    # Cache static assets
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

The SPA is served from root because Traefik strips the `/financetracker` prefix before forwarding to the web service.

## Dockerfile (Multi-Stage)

| Stage | Base Image | Purpose |
|-------|-----------|---------|
| `deps` | `node:20-alpine` | `npm ci` for layer caching |
| `dev` | `node:20-alpine` | Vite dev server on port 5173 |
| `build` | `node:20-alpine` | Static production build |
| `prod` | `nginx:alpine` | Serve static files |

## Adding a New Page

1. Define types in `contracts/`
2. Create API service in `api/`
3. Create Vue Query composable in `composables/`
4. Create page component in `pages/`
5. Create sub-components in `components/`
6. Add route in `router/index.ts`
