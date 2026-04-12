# Frontend — CHOAM Web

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
| Font | JetBrains Mono (Google Fonts) | — |
| PWA | vite-plugin-pwa | 1.x |
| Styling | SCSS/Sass | — |
| App Version | — | 0.2.0 |

## Project Structure

```
src/choam-web/
├── src/
│   ├── main.ts                    # Entry point (Vue app + plugins)
│   ├── App.vue                    # Root component
│   ├── auth/
│   │   ├── authService.ts         # OIDC UserManager config (Keycloak)
│   │   └── useAuth.ts             # Reactive auth state composable
│   ├── router/
│   │   └── index.ts               # Vue Router config + auth guard
│   ├── api/
│   │   ├── http.ts                # Generic fetch wrapper + Bearer token
│   │   ├── chatService.ts         # Chat SSE streaming client
│   │   ├── categoryService.ts     # Category REST client
│   │   └── transactionService.ts  # Transaction REST client
│   ├── contracts/
│   │   ├── categories.ts          # Category TypeScript types
│   │   ├── chat.ts                # Chat message and request types
│   │   └── transactions.ts        # Transaction TypeScript types
│   ├── composables/
│   │   ├── useCategories.ts       # Vue Query composable for categories
│   │   ├── useChat.ts             # Chat state composable (session-scoped)
│   │   ├── useTransactions.ts     # Vue Query composable for transactions
│   │   ├── useMonth.ts            # Month filter state composable
│   │   └── usePwaUpdate.ts        # PWA update notification (see [[PWA]])
│   ├── pages/
│   │   ├── TransactionsPage.vue   # Ledger page (transactions)
│   │   ├── AuthCallbackPage.vue   # OIDC callback (code → token exchange)
│   │   ├── ChatPage.vue           # AI chat with transaction proposals
│   │   ├── AnalyticsPage.vue      # Analytics (placeholder)
│   │   └── SettingsPage.vue       # Settings (placeholder)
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
├── public/
│   ├── avatars/                   # User avatar icons (pixel-art)
│   └── icons/                     # PWA icons (CHOAM crest)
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
const data = await api<Transaction[]>("/transactions");
const created = await api<Transaction>("/transactions", {
  method: "POST",
  body: JSON.stringify(payload),
});
```

- Base URL from `VITE_API_BASE_URL` (default: `/api`)
- Automatic `Content-Type: application/json` header
- **Bearer token injection**: Reads current JWT from `useAuth().getAccessToken()` on every call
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
const routes = [
  { path: "/auth/callback", name: "auth-callback", component: AuthCallbackPage },
  {
    path: "/",
    component: MainLayout,
    children: [
      { path: "", name: "ledger", component: TransactionsPage },
      { path: "chat", name: "chat", component: ChatPage },
      { path: "analytics", name: "analytics", component: AnalyticsPage },
      { path: "settings", name: "settings", component: SettingsPage },
    ]
  },
  { path: "/:pathMatch(.*)*", redirect: "/" }
];
```

- **Base Path:** `/` (subdomain-based routing)
- **Routes:** `/` (Ledger), `/chat`, `/analytics`, `/settings`, `/auth/callback`
- **Auth Guard:** `beforeEach` hook redirects unauthenticated users to Keycloak (skips `/auth/callback`)
- **Catch-all:** Redirects unknown paths to `/`

## Navigation

### Desktop (> 600px)

The top navigation bar contains:
- **CHOAM** logo (links to `/`, the Ledger page)
- Nav links: Chat, Analytics, Settings (active state based on current route)
- User badge with random avatar and username from JWT (`preferred_username`)
- Clicking the avatar triggers logout (redirect to Keycloak)

### Mobile (< 600px)

Desktop nav links are hidden. A **bottom tab bar** appears with icons and labels for Ledger, Chat, Analytics, and Settings. Active tab is highlighted in gold.

### Avatar System

Each session gets a random pixel-art avatar from `/avatars/` (cloak.png, fremen-mask.png, tleilaxu.png), persisted in `sessionStorage`.

## Design System

### Typography

JetBrains Mono is used throughout (body, headlines, labels). Loaded via Google Fonts.

### Color Palette

Quasar theme colors (`src/styles/quasar-variables.scss`):

| Token | Value | Name |
|-------|-------|------|
| `$primary` | `#A87B3C` | Dusty Bronze |
| `$secondary` | `#5F6B4F` | Faded Military Green |
| `$accent` | `#C6924A` | Sand Bronze |
| `$dark` | `#12110F` | Warm Black |
| `$dark-page` | `#0B0A09` | Deep Desert Night |
| `$positive` | `#6B7757` | Muted Olive |
| `$negative` | `#6E2C24` | Rust Red |

CSS custom properties (`src/styles/globals.scss`):

| Token | Value | Usage |
|-------|-------|-------|
| `--sand-gold` | `#D4A017` | Accent color, active states, buttons |
| `--surface` | `#000000` | Page background |
| `--surface-container-high` | `#141414` | Card borders, input backgrounds |
| `--on-surface` | `#e2e2e2` | Primary text |
| `--on-surface-variant` | `#777777` | Secondary text, labels |

### Visual Style

- Sharp corners (`border-radius: 0`) on all Quasar components
- Film grain texture overlay on body (opacity 0.02)
- Dark theme throughout
- Gold selection highlight

### Banking-Style Amount Input

The transaction form uses a cents-based integer input that shifts digits from right to left (like the Sparkasse app). Implemented with a `@keydown` handler — no external library. Uses `@beforeinput.prevent` instead of `readonly` to preserve Quasar's focus styling.

## Vite Configuration

Key settings in `vite.config.ts`:

```typescript
export default defineConfig({
  base: "/",
  server: {
    proxy: {
      "/api": {
        target: process.env.VITE_API_PROXY_TARGET ?? "http://localhost:5184",
        changeOrigin: true,
      },
    },
  },
});
```

- **Proxy target:** Defaults to `http://localhost:5184` (local Visual Studio backend). Docker Compose overrides to `http://api:8080` via `VITE_API_PROXY_TARGET` env var.
- **HMR:** WebSocket over WSS through Cloudflare Tunnel (remote dev)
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

The SPA is served from root. Subdomain-based routing means no path prefix stripping is needed.

## AI Chat

The `/chat` page provides an AI-powered chat interface for creating transactions via natural language.

### Architecture

```
ChatPage.vue → useChat() → chatService.ts → POST /api/chat (SSE) → Ollama
                              ↓
                         useTransactions().create → POST /api/transactions
```

### Chat Service (`api/chatService.ts`)

Handles the SSE streaming connection to the backend:

- `streamChat(request, onToken)` — sends a chat request, calls `onToken` for each streamed token, returns the full message and optional `TransactionCreateDto` proposal
- `checkAvailability()` — checks if Ollama is reachable via `GET /api/chat/available`

The SSE stream is parsed manually from the `ReadableStream` — each `event: token` delivers one text chunk, `event: done` delivers the parsed proposal.

### Chat Composable (`composables/useChat.ts`)

Manages chat state at **module level** (not inside the function), so messages survive route changes within the same session:

- `messages` — reactive array of `ChatMessage` (role, content, optional proposal)
- `isStreaming` — true while AI is generating a response
- `isAvailable` — Ollama reachability status
- `send(text)` — appends user message, streams AI response, attaches proposal if detected
- `clearMessages()` — resets conversation

State is cleared on page reload or logout (Keycloak redirect triggers full reload).

### Human-in-the-Loop Flow

When the AI detects a transaction in the user's message, it returns a `TransactionCreateDto` as a proposal. The ChatPage renders a **Proposal Card** with three actions:

| Action | Behavior |
|--------|----------|
| **Confirm** | Sends the proposal as-is to `POST /api/transactions` via `useTransactions().create` |
| **Edit** | Opens the `TransactionForm` dialog with pre-filled values, user can modify before creating |
| **Discard** | Removes the proposal from the message, continues chat |

The AI never creates, edits, or deletes transactions directly.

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
