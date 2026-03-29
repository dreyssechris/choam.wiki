# Progressive Web App (PWA)

## Overview

The Finance Tracker frontend is configured as a **Progressive Web App (PWA)**. This makes the application installable on mobile devices and desktops, provides offline capability for the app shell, and enables intelligent caching of API responses.

**Important:** The PWA is only active in **production builds**. During development (`npm run dev`), no service worker is registered and the app behaves like a standard web application.

---

## Why a PWA?

A PWA was chosen over a native app because:

- **No app store required** — users install directly from the browser
- **Single codebase** — no separate iOS/Android projects to maintain
- **Instant updates** — new versions are deployed via the existing CI/CD pipeline, no app store review process
- **Low effort** — a Vite plugin handles most of the complexity
- **Offline resilience** — the app remains usable even when the Raspberry Pi or network is temporarily unavailable

---

## Why vite-plugin-pwa?

The PWA functionality is implemented using [`vite-plugin-pwa`](https://vite-pwa-org.netlify.app/). This plugin was chosen because:

1. **Build-time integration** — Vite is not just a dev server, it is also the production build tool (using Rollup under the hood). The plugin hooks into this build process to automatically generate the service worker and web manifest.
2. **Workbox under the hood** — The plugin uses Google's [Workbox](https://developer.chrome.com/docs/workbox/) library to generate an optimized service worker with precaching and runtime caching strategies, without having to write the service worker manually.
3. **Declarative configuration** — Caching strategies, manifest metadata, and icons are defined declaratively in `vite.config.ts` instead of maintaining a separate `sw.js` file.
4. **Vue integration** — Provides a `virtual:pwa-register/vue` module with reactive refs for detecting updates, which integrates naturally with Vue's reactivity system.

Without the plugin, the service worker and manifest would need to be written and maintained manually — error-prone and tedious, especially keeping the precache manifest (list of hashed asset URLs) in sync with each build.

---

## How It Works

### Service Worker

A **service worker** is a script that the browser runs in the background, separate from the web page. It acts as a programmable network proxy — it intercepts every network request the app makes and can decide how to respond.

When the production build runs (`npm run build`), `vite-plugin-pwa` generates a file called `sw.js` in the build output. This service worker:

1. **Precaches the app shell** — During installation, the service worker downloads and caches all static assets (HTML, JS, CSS, fonts, icons) that make up the application. These are identified by content hashes in their filenames (e.g., `index-a1b2c3.js`), so each build produces a new unique cache.
2. **Intercepts network requests** — After activation, the service worker sits between the app and the network. Every fetch request passes through it.
3. **Applies caching strategies** — Based on the URL pattern, the service worker decides whether to serve from cache, from the network, or a combination (see [Caching Strategies](#caching-strategies) below).

### Web Manifest

The build also generates `manifest.webmanifest`, a JSON file that tells the browser:

- The app's name, description, and theme color
- Which icons to use for the homescreen and splash screen
- That the app should run in `standalone` mode (no browser chrome — looks like a native app)
- The scope and start URL (`/financetracker/`)

This manifest is what enables the browser's "Install App" / "Add to Home Screen" prompt.

---

## Caching Strategies

The service worker uses different strategies depending on what type of resource is being requested:

### App Shell — Precache (Cache Only)

All static build assets (HTML, JS, CSS, fonts) are precached during service worker installation. On subsequent visits, these are served directly from cache without any network request. This is why the app loads instantly and still displays even when the server is offline.

A new deployment generates a new service worker with an updated precache manifest. The browser detects the change and downloads the new assets in the background (see [Update Behavior](#update-behavior)).

### API Calls — NetworkFirst

```
URL Pattern: /financetracker/api/*
Strategy:    NetworkFirst
Timeout:     10 seconds
Cache:       Up to 50 responses, max 24 hours
```

For API requests (transactions, categories, etc.), the service worker **tries the network first**. If the server responds within 10 seconds, the fresh data is returned and also stored in cache. If the network is unavailable or times out, the **last cached response** is served instead.

This means:
- **Online:** Users always see fresh data from the API
- **Offline:** Users see the last successfully fetched data (read-only)
- **Slow connection:** After 10 seconds, cached data is shown while the network request continues in the background

### Static Assets — CacheFirst

```
URL Pattern: *.js, *.css, *.woff2
Strategy:    CacheFirst
Cache:       Up to 100 entries, max 1 year
```

```
URL Pattern: *.png, *.jpg, *.svg, *.ico
Strategy:    CacheFirst
Cache:       Up to 50 entries, max 30 days
```

Static assets that are not part of the precache (e.g., dynamically loaded chunks, images) are served from cache first. The network is only used if the asset is not yet cached. Since Vite uses content hashes in filenames, a changed file always has a new URL and will be fetched fresh.

---

## Update Behavior

### How Updates Are Detected

When a user opens the app, the browser checks if the `sw.js` file has changed (byte-for-byte comparison). If a new version has been deployed:

1. The browser downloads the new service worker in the background
2. The new service worker installs and precaches the updated assets
3. The new service worker enters a **waiting** state — it does not activate yet
4. The `usePwaUpdate` composable detects this and shows a notification: **"Eine neue Version ist verfügbar."**
5. The user can choose:
   - **"Aktualisieren"** — activates the new service worker and reloads the page
   - **"Später"** — dismisses the notification; the old version continues running

### What Happens on the Old Version

Until the user clicks "Aktualisieren", they continue using the **old version** of the frontend. This is important to understand:

- **API calls still work normally.** The API endpoints on the backend are not versioned by the frontend version. A transaction created or edited on the old frontend version is sent as the same HTTP request to the same API endpoint. The backend processes it identically.
- **Data is not lost.** All changes (creating, editing, deleting transactions) are sent directly to the backend API via normal HTTP requests. The service worker only caches the *responses* — it does not intercept or modify outgoing mutations. There is no local-only state.
- **No conflict between versions.** Since the frontend is a thin client that reads from and writes to the API, using an older frontend version is functionally equivalent to using the current one — unless the new version introduced a breaking API change (new required fields, changed endpoints, etc.). In that case the backend would return validation errors, which the old frontend would display.
- **The update activates on next full reload.** Even without clicking "Aktualisieren", the new service worker will eventually activate when all tabs of the app are closed and reopened.

**In summary:** It is safe to continue working on an old version. The user will not lose data or cause inconsistencies. The update notification is a convenience, not an urgency.

---

## Offline Behavior

When the Raspberry Pi is off, the network is down, or the Cloudflare Tunnel is unavailable:

| Action | Behavior |
|--------|----------|
| **Open the app** | Works — app shell is served from precache |
| **View transactions** | Shows last cached API response (may be stale) |
| **Create/edit/delete** | Fails — mutation requests cannot reach the backend. The app will show an error. |
| **Navigate between pages** | Works — all routes are served from the cached app shell |

The PWA does **not** implement offline write support (no outbox/queue pattern). All write operations require a live connection to the backend. This is a deliberate decision — offline writes would require conflict resolution logic and significantly increase complexity. For a personal finance app accessed primarily at home (where the Pi runs), this is an acceptable trade-off.

---

## Configuration Reference

### vite.config.ts

The PWA is configured in `vite.config.ts` as a Vite plugin:

```typescript
VitePWA({
  registerType: 'prompt',           // Show notification instead of auto-reload
  scope: '/financetracker/',         // SW controls only this path
  manifest: { ... },                 // Web manifest (name, icons, colors)
  workbox: {
    navigateFallback: '/financetracker/index.html',
    runtimeCaching: [ ... ],         // NetworkFirst for API, CacheFirst for assets
  },
})
```

Key setting: `registerType: 'prompt'` means the app does **not** auto-reload when an update is found. Instead, the `usePwaUpdate` composable handles the notification.

### nginx.conf

The production nginx config includes special handling for PWA files:

```nginx
# Service worker must not be cached — browsers need to detect changes
location = /sw.js {
    add_header Cache-Control "no-cache";
}

# Manifest should also be fresh
location = /manifest.webmanifest {
    add_header Cache-Control "no-cache";
}
```

These exact-match locations prevent nginx from applying the 1-year cache rule that applies to other static assets. If `sw.js` were cached for a year, browsers would never detect updates.

### Icons

PWA icons are stored in `public/icons/`:

| File | Size | Purpose |
|------|------|---------|
| `pwa-192x192.png` | 192x192 | Homescreen icon, favicon |
| `pwa-512x512.png` | 512x512 | Splash screen, maskable icon |

These are placeholder icons. Replace them with a proper logo while keeping the same filenames and sizes.

### usePwaUpdate Composable

Located at `src/composables/usePwaUpdate.ts`. Called once in `App.vue`. Uses Quasar's `Notify` plugin to show the update prompt. Safe to call in all environments — in development (where no service worker is registered), it is a no-op.

### pwa.d.ts — TypeScript Declaration

The `usePwaUpdate` composable imports from `virtual:pwa-register/vue`:

```typescript
import { useRegisterSW } from 'virtual:pwa-register/vue'
```

This module does not exist as a real file on disk — it is a **virtual module** generated at build time by `vite-plugin-pwa`. Vite resolves it correctly at build time, but TypeScript's type checker (`vue-tsc`) does not know about Vite's virtual modules. Without a declaration, TypeScript would report an error on every import from this module, and the type check step in the build (`vue-tsc --noEmit`) would fail.

The file `src/pwa.d.ts` solves this by referencing the type definitions that `vite-plugin-pwa` already ships:

```typescript
/// <reference types="vite-plugin-pwa/vue" />
```

This tells TypeScript: "this virtual module exists, and here are its types." It is only relevant for the type checker — it has no effect at runtime.

---

## Files

| File | Role |
|------|------|
| `vite.config.ts` | PWA plugin configuration (manifest, workbox, caching) |
| `index.html` | Meta tags (theme-color, apple-touch-icon) |
| `nginx.conf` | Cache headers for sw.js and manifest |
| `public/icons/pwa-192x192.png` | Homescreen icon |
| `public/icons/pwa-512x512.png` | Splash screen / maskable icon |
| `src/composables/usePwaUpdate.ts` | Update notification composable |
| `src/App.vue` | Wires up the update composable |
| `src/pwa.d.ts` | TypeScript declaration for the virtual PWA module (see above) |
