# CHOAM

**CHOAM** is a full-stack personal finance application for managing income, expenses, and investments. It runs on a **K3s cluster on a Raspberry Pi** and is accessible via a **Cloudflare Tunnel**.

## Tech Stack

| Layer              | Technology                                         |
|--------------------|-----------------------------------------------------|
| **Frontend**       | Vue 3, Quasar 2, TypeScript, Vite 7, TanStack Query |
| **Backend**        | ASP.NET Core 10, Entity Framework Core 10           |
| **Database**       | PostgreSQL 16 (Alpine)                              |
| **Orchestration**  | K3s (Lightweight Kubernetes)                        |
| **GitOps**         | Flux CD v2                                          |
| **Reverse Proxy**  | Traefik (built-in with K3s)                         |
| **CI/CD**          | GitHub Actions (ARM64 cross-compilation)            |
| **Auth**           | Keycloak 26 (OIDC / SSO)                           |
| **Remote Access**  | Cloudflare Tunnel                                   |
| **Hosting**        | Raspberry Pi (Ubuntu Server, arm64)                 |

## Wiki Overview

### Project
- [[Architecture]] — System architecture, Clean Architecture layers, data model
- [[Roadmap]] — Version planning and planned features

### Setup & Operations
- [[Authentication]] — Keycloak SSO, OIDC, JWT validation, roles, deployment
- [[Getting-Started]] — Set up and run the project (local & remote)
- [[Raspberry-Pi-Setup]] — K3s installation, Flux bootstrap, secrets management
- [[Infrastructure]] — Kubernetes manifests, Traefik, Cloudflare Tunnel, Flux CD
- [[CI-CD]] — GitHub Actions pipelines, GitOps deployment flow
- [[Cloudflare-Tunnel]] — Remote access, SSH config, tunnel operations
- [[Backups]] — PostgreSQL backup strategy, local + R2, restore procedures

### Development
- [[Backend]] — Clean Architecture, API endpoints, entities, services
- [[Frontend]] — Vue 3 components, composables, API layer, Quasar UI
- [[PWA]] — Progressive Web App: service worker, caching, offline behavior, update flow
- [[Development-Guide]] — Coding conventions, patterns, workflow

### AI
- [[Ollama]] — Local LLM runtime: how LLMs work, Ollama setup, API, function calling, CHOAM integration

---

> **Note:** This wiki is the central knowledge base for the project. When adding a new service or microservice, create a dedicated wiki page under the *Development* section and link it here.
