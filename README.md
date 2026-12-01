# Global Business Suite (GBS)

> **One Platform. Every Business. Unlimited Growth.**
> Multi-tenant SaaS platform for social media management, Google Business Profile (GBP) automation, CRM, billing, AI content & workflow orchestration, and white-label enterprise governance across web portals, REST APIs, and Expo mobile apps.

---

## Table of Contents

- [Architecture & Monorepo Overview](#architecture--monorepo-overview)
- [Application & Port Matrix](#application--port-matrix)
- [Shared Packages](#shared-packages)
- [Core Platform Capabilities](#core-platform-capabilities)
- [API Gateway Endpoints & Middleware](#api-gateway-endpoints--middleware)
- [Prerequisites](#prerequisites)
- [Quick Start (Local Development)](#quick-start-local-development)
- [Setup & Orchestration Scripts (Windows)](#setup--orchestration-scripts-windows)
- [Docker Compose Stack](#docker-compose-stack)
- [Environment Configuration](#environment-configuration)
- [Testing & Quality Verification](#testing--quality-verification)
- [Deployment](#deployment)
- [Repository Structure](#repository-structure)
- [Documentation Index](#documentation-index)

---

## Architecture & Monorepo Overview

Global Business Suite (also referenced in internal documentation as **Dhandha AI Enterprise**) is organized as a **pnpm** workspace monorepo orchestrated with **Turborepo** (`turbo.json`):

```text
┌───────────────────────────┐   ┌───────────────────────────┐
│   Web Portals (Next.js)   │   │  Mobile Apps (Expo / RN)  │
│  Admin (:3000)            │   │  Admin Mobile (:8081)     │
│  Partner (:3001)          │   │  Partner Mobile (:8082)   │
│  Customer (:3002)         │   │  Customer Mobile (:8083)  │
│  Web / Marketing (:3003)  │   └─────────────┬─────────────┘
└─────────────┬─────────────┘                 │
              │       REST / JSON (JWT)       │
              └───────────────┬───────────────┘
                              ▼
              ┌───────────────────────────────┐
              │   Express API Gateway (:4000) │
              │   • /api/v1/* & /api-docs     │
              │   • /health & /metrics        │
              │   • Background Workers        │
              └───────┬───────────────┬───────┘
                      │               │
         Prisma ORM   ▼               ▼   BullMQ / Cache
         ┌────────────────┐       ┌────────────────┐
         │ SQLite (Dev) / │       │    Redis 7     │
         │ PostgreSQL 15  │       │ (Docker/Prod)  │
         └────────────────┘       └────────────────┘
```

---

## Application & Port Matrix

| Application | Directory | Stack | Dev Port | Primary Purpose |
| :--- | :--- | :--- | :---: | :--- |
| **Admin Portal** | [`apps/admin-portal`](./apps/admin-portal) | Next.js `^14.2.0`, React `^18.2.0` | `3000` | Super Admin command center: tenants, IAM/RBAC, AI providers, branding, approvals, audit logs |
| **Partner Portal** | [`apps/partner-portal`](./apps/partner-portal) | Next.js `^14.2.0`, React `^18.2.0` | `3001` | Agency partner workspace: client management, bulk social scheduling, GBP reviews, billing |
| **Customer Portal** | [`apps/customer-portal`](./apps/customer-portal) | Next.js `16.2.12`, React `19.2.4` | `3002` | Business owner workspace: Marketing Score KPIs, GBP reviews, social calendar, AI studio |
| **Web Portal** | [`apps/web-portal`](./apps/web-portal) | Next.js `16.2.11`, React `19.2.4` | `3003` | Public marketing site, product showcase, and CAPTCHA-protected lead capture |
| **API Gateway** | [`apps/api`](./apps/api) | Express `^4.19.2`, TypeScript, Prisma, BullMQ | `4000` | Central REST API (`/api/v1/*`), Swagger (`/api-docs`), health/metrics, background workers |
| **Admin Mobile** | [`apps/admin-mobile`](./apps/admin-mobile) | Expo `~57.0.12`, React `19.2.3` | `8081` | Super Admin mobile companion (Expo / Expo Web) |
| **Partner Mobile** | [`apps/partner-mobile`](./apps/partner-mobile) | Expo `~57.0.12`, React `19.2.3` | `8082` | Agency partner mobile companion (Expo / Expo Web) |
| **Customer Mobile** | [`apps/customer-mobile`](./apps/customer-mobile) | Expo `~57.0.12`, React `19.2.3` | `8083` | End-client mobile companion (Expo / Expo Web) |

---

## Shared Packages

- **[`packages/database`](./packages/database)** (`@saas/database`)
  - Prisma `^6.4.0` schema ([`schema.prisma`](./packages/database/prisma/schema.prisma)) defining **209** models (SQLite datasource for local development; PostgreSQL supported in Docker Compose).
  - Includes seed scripts (`prisma/seed.ts`, `seed-users.ts`, `seed-ai-settings.ts`), database migrations, backups, and maintenance scripts (`backup-restore-strategy.ts`, `check-data-integrity.ts`, `partitioning-and-performance.sql`).
- **[`packages/gbs-design-system.css`](./packages/gbs-design-system.css)**
  - Shared CSS design tokens (`--gbs-*`), dark/light theme definitions (`data-theme="light|dark"`), glassmorphism styles, typography, and reusable UI primitives.

---

## Core Platform Capabilities

1. **Identity, Access Management & Security**
   - JWT authentication, multi-provider OAuth SSO, RFC 6238 TOTP MFA (`mfaService.ts`), password policy enforcement, session/device tracking, and SVG + PCM WAV audio CAPTCHA (`svg-captcha` via `captchaService.ts`).
   - Granular RBAC with role simulation, organizational hierarchy, approval workflows, feature flags, and compliance audit logging.
2. **AI Engine, Agents & Automation**
   - Multi-provider AI governance (`/api/v1/ai-providers`, `/api/v1/tenant-ai`), AI agents (`/api/v1/ai-agents`), RAG knowledge base (`/api/v1/ai-knowledge`), AI workflows (`/api/v1/ai-workflows`), and Social AI Studio (`/api/v1/social/ai`) for generated posts and media assets.
3. **Google Business Profile & Social Suite**
   - GBP sync worker (`gbpSyncWorker.ts`), location & review management (`/api/v1/gbp`, `/api/v1/reviews`), scheduled social publishing (`socialPublisherWorker.ts`), engagement, and social listening.
4. **CRM, Customer Engagement & Monetization**
   - Full CRM suite (leads, contacts/accounts, marketing, customer success, documents), unified inbox (`/api/v1/inbox`), call center (`/api/v1/calls`), bookings/appointments (`/api/v1/bookings`), WhatsApp marketing (`/api/v1/whatsapp-marketing`), communication center, and business directory.
   - Enterprise billing, subscriptions, upgrade requests, registration approvals, and subscription-tier middleware gating.
5. **White-Label & Ecosystem**
   - White-label branding (`/api/v1/whitelabel`), global search (`/api/v1/search`), notifications, release management, file storage, and developer/ecosystem APIs.

---

## API Gateway Endpoints & Middleware

The Express gateway (`apps/api/src/index.ts`) provides:

- **Security & Observability Middleware**:
  - `helmet` (CSP, HSTS, referrer policy), origin-restricted `cors` (ports `3000–3003`, `8081–8083`, plus configured portal URLs), `express-rate-limit` (200 requests per 15 minutes on `/api/`), request IDs, Prometheus-style `/metrics`, and global error handling.
- **Core Service Endpoints**:
  - `GET /` — Gateway service status & version JSON.
  - `GET /health` — Live subsystem health check probing SQLite/PostgreSQL connectivity (`SELECT 1`), optional Redis `PING`, AI key presence, background workers, and heap/uptime telemetry.
  - `GET /api-docs` — Interactive Swagger/OpenAPI documentation.
  - `GET /metrics` — Runtime metrics endpoint.
  - `/generated-media/*` — Immutable static serving of generated social media assets.
- **Versioned API Routers (`/api/v1/*`)**:
  - Mounted across auth, tenants, users, clients, partner/customer portals, IAM, MFA, roles, audit logs, compliance, AI platform/agents/knowledge/workflows/providers, GBP, reviews, social publishing/engagement/listening, automation, CRM (`leads`, `marketing`, `customer-success`, `documents`, `ai`, `integrations`), billing/subscriptions, bookings, unified inbox, call center, WhatsApp marketing, business directory, white-label, search, notifications, feature flags, and approval workflows (with legacy `/api/*` aliases on core routes).

---

## Prerequisites

- **Node.js**: `>= 22` (per `package.json` `engines.node`)
- **pnpm**: `11.18.0` (declared in `packageManager`)
- **Database**: SQLite (zero-config local default via Prisma) or PostgreSQL 15 + Redis 7 (via Docker Compose)
- **Optional**:
  - **Docker & Docker Compose** (for containerized stack or Postgres/Redis)
  - **Windows PowerShell** (to use `setup.ps1`, `setup_local.ps1`, and `setup_deployment.ps1`)
  - **Google Chrome** or Playwright Chromium (for `pnpm test:e2e`)

---

## Quick Start (Local Development)

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Initialize & Seed the Database

Run the `@saas/database` workspace scripts to generate the Prisma client, push the schema, and seed default accounts and settings:

```bash
pnpm --filter @saas/database build
pnpm --filter @saas/database db:push
pnpm --filter @saas/database seed
```

Optional additional seeders in `packages/database/`:

```bash
pnpm --filter @saas/database exec ts-node seed-users.ts
pnpm --filter @saas/database exec ts-node seed-ai-settings.ts
```

### 3. Start All Development Servers

```bash
pnpm dev
```

Or run individual workspaces:

```bash
pnpm --filter api dev
pnpm --filter admin-portal dev
pnpm --filter partner-portal dev
pnpm --filter customer-portal dev
pnpm --filter web-portal dev
```

To run the Expo mobile apps in web preview mode:

```bash
pnpm --filter admin-mobile web -- --port 8081
pnpm --filter partner-mobile web -- --port 8082
pnpm --filter customer-mobile web -- --port 8083
```

### 4. Local Service URLs & Seeded Credentials

- **Admin Portal**: `http://localhost:3000` (`admin@enterprise.com` / `Admin@1234!`)
- **Partner Portal**: `http://localhost:3001` (`partner@demo.com` / `Partner@1234!`)
- **Customer Portal**: `http://localhost:3002` (`customer@demo.com` / `Customer@1234!`)
- **Web Portal**: `http://localhost:3003`
- **API Gateway**: `http://localhost:4000`
- **Swagger API Docs**: `http://localhost:4000/api-docs`
- **Health Check**: `http://localhost:4000/health`

---

## Setup & Orchestration Scripts (Windows)

Three PowerShell scripts at the repository root automate local orchestration and production builds (detailed comparison in [`docs/setup_scripts_comparison.md`](./docs/setup_scripts_comparison.md)):

| Script | Purpose | Common Usage |
| :--- | :--- | :--- |
| [`setup.ps1`](./setup.ps1) | Master dispatcher forwarding flags to local or deployment scripts | `.\setup.ps1` |
| [`setup_local.ps1`](./setup_local.ps1) | Cleans ports (`3000–3003`, `4000`, `5555`, `8081–8083`), syncs/seeds Prisma DB, and opens all 9 local service windows + browser tabs | `.\setup.ps1 -Action start` / `.\setup.ps1 -Action stop -DeepClean` |
| [`setup_deployment.ps1`](./setup_deployment.ps1) | Runs `pnpm build`, pushes Prisma schema, and prints PM2 deployment instructions | `.\setup.ps1 -Action deploy` |

---

## Docker Compose Stack

[`docker-compose.yml`](./docker-compose.yml) defines a full multi-container stack on the `gbs-network` bridge network with persistent `pgdata` and `redisdata` volumes:

| Service | Image / Context | Port | Notes |
| :--- | :--- | :---: | :--- |
| `db` | `postgres:15-alpine` | `5432` | Healthchecked PostgreSQL database (`enterprise_db`) |
| `redis` | `redis:7-alpine` | `6379` | Append-only Redis cache & BullMQ backend |
| `api` | `./apps/api/Dockerfile` | `4000` | Express API Gateway (waits on healthy `db` & `redis`) |
| `admin-portal` | `./apps/admin-portal/Dockerfile` | `3000` | Next.js Admin Portal |
| `partner-portal` | `./apps/partner-portal/Dockerfile` | `3001` | Next.js Partner Portal |
| `customer-portal` | `./apps/customer-portal/Dockerfile` | `3002` | Next.js Customer Portal |
| `web-portal` | `./apps/web-portal/Dockerfile` | `3003` | Next.js Public Marketing Portal |

Start the containerized stack:

```bash
docker compose up -d --build
```

---

## Environment Configuration

For local and Docker deployments, configure `.env` with the variables expected by `apps/api` and `docker-compose.yml`:

```env
NODE_ENV=development
PORT=4000

# Database & Redis (SQLite is configured in prisma/schema.prisma for local dev)
DATABASE_URL=postgresql://postgres:changeme_in_production@localhost:5432/enterprise_db
REDIS_URL=redis://:changeme_in_production@localhost:6379

# Authentication (JWT_SECRET is strictly required when NODE_ENV=production)
JWT_SECRET=replace-with-strong-secret
JWT_EXPIRES_IN=24h

# OAuth SSO Providers (optional)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
APPLE_CLIENT_ID=

# Portal Origins
ADMIN_URL=http://localhost:3000
PARTNER_URL=http://localhost:3001
CUSTOMER_URL=http://localhost:3002
WEB_URL=http://localhost:3003

# AI Providers (optional — reported by /health)
GEMINI_API_KEY=
OPENAI_API_KEY=
```

---

## Testing & Quality Verification

### Workspace Build, Lint & Unit Tests

```bash
pnpm build          # Build all apps & packages via Turborepo
pnpm lint           # Lint across workspaces
pnpm test           # Run workspace test suites (Jest + Supertest in apps/api)
pnpm format         # Format TypeScript and Markdown with Prettier
```

### Playwright End-to-End Tests (`e2e/`)

See [`e2e/README.md`](./e2e/README.md) and [`playwright.config.ts`](./playwright.config.ts):

```bash
pnpm test:e2e           # Run full Playwright E2E suite (starts API + portals + Expo web)
pnpm test:e2e:list      # List all E2E specs without executing
pnpm test:e2e:headed    # Run with visible browser
pnpm test:e2e:ui        # Launch Playwright UI runner
```

> **Note:** Stop any running `setup.ps1` API server on port `4000` before running `pnpm test:e2e` so Playwright can manage the test API lifecycle cleanly. On non-Windows or CI environments without Chrome installed, set `PLAYWRIGHT_CHANNEL=bundled` after running `pnpm exec playwright install chromium`.

### Utility Verification Scripts (`scripts/`)

```bash
node scripts/validate_docs.mjs      # Verifies docs/ coverage against all 209 Prisma models
node scripts/test_master_suite.mjs  # Runs API smoke, CAPTCHA/WAV, and endpoint checks against :4000
```

- [`scripts/test_all_services.ps1`](./scripts/test_all_services.ps1) — PowerShell verification script across local services.

---

## Deployment

- **Vercel (Frontend & Serverless/Decoupled)**: Follow [`VERCEL_DEPLOYMENT.md`](./VERCEL_DEPLOYMENT.md) and [`VERCEL_DEPLOYMENT_GUIDE.md`](./VERCEL_DEPLOYMENT_GUIDE.md).
- **VM / PM2 / Node Hosting**: Run `.\setup_deployment.ps1 -Action deploy` to compile workspace bundles, synchronize the Prisma schema, and generate PM2 startup commands.
- **Docker**: Deploy the full 7-service stack with `docker compose up -d --build`.

---

## Repository Structure

```text
Global-Business-Suite/
├── apps/
│   ├── admin-portal/               # Next.js 14 Super Admin web portal (:3000)
│   ├── partner-portal/             # Next.js 14 Partner web portal (:3001)
│   ├── customer-portal/            # Next.js 16 Customer web portal (:3002)
│   ├── web-portal/                 # Next.js 16 Public marketing site (:3003)
│   ├── api/                        # Express TypeScript API gateway & workers (:4000)
│   ├── admin-mobile/               # Expo React Native Admin app (:8081)
│   ├── partner-mobile/             # Expo React Native Partner app (:8082)
│   └── customer-mobile/            # Expo React Native Customer app (:8083)
├── packages/
│   ├── database/                   # @saas/database (Prisma schema, migrations, seeds, backups)
│   └── gbs-design-system.css       # Shared CSS design tokens & theme variables
├── docs/                           # Architecture guides, subsystem manuals & release notes
│   ├── artifacts/                  # Implementation overview, setup & walkthrough artifacts
│   └── integrations/               # Google Business Profile & AI setup guides
├── functionality/                  # Page-by-page functional documentation (01–09)
├── e2e/                            # Playwright E2E test specs & helpers
├── scripts/                        # Documentation validation & master test suite scripts
├── dhandha-ai/                     # Visual reference media assets
├── .agents/                        # AI agent instructions & domain skills
├── setup.ps1                       # Master PowerShell setup dispatcher
├── setup_local.ps1                 # Local dev orchestrator (ports, DB seed, 9 windows)
├── setup_deployment.ps1            # Production build & DB migration script
├── docker-compose.yml              # 7-service Docker Compose stack
├── package.json                    # Root pnpm workspace scripts & devDependencies
├── pnpm-workspace.yaml             # Workspace package globs & build allowlists
├── turbo.json                      # Turborepo task pipeline configuration
├── playwright.config.ts            # Root Playwright configuration
├── VERCEL_DEPLOYMENT.md            # Vercel deployment reference
└── VERCEL_DEPLOYMENT_GUIDE.md      # Step-by-step Vercel deployment guide
```

---

## Documentation Index

### Architecture & Setup
- [`docs/overview.md`](./docs/overview.md) — System architecture overview & security capabilities
- [`docs/master_system_architecture.md`](./docs/master_system_architecture.md) — Master system architecture specification
- [`docs/apps_structure.md`](./docs/apps_structure.md) — Monorepo applications & shared packages breakdown
- [`docs/database_schema.md`](./docs/database_schema.md) — Complete Prisma schema reference (209 models)
- [`docs/setup_guide.md`](./docs/setup_guide.md) — Developer & admin setup guide
- [`docs/setup_scripts_comparison.md`](./docs/setup_scripts_comparison.md) — Comparison of `setup.ps1`, `setup_local.ps1`, and `setup_deployment.ps1`
- [`docs/gbs_design_system_master_guide.md`](./docs/gbs_design_system_master_guide.md) — GBS design tokens & UI guidelines

### Portal, API & Subsystem Guides
- [`docs/api_reference.md`](./docs/api_reference.md) & [`docs/api_crm.md`](./docs/api_crm.md) — REST API & CRM endpoint references
- [`docs/frontend_portals.md`](./docs/frontend_portals.md), [`docs/admin_portal_guide.md`](./docs/admin_portal_guide.md), [`docs/partner_portal_guide.md`](./docs/partner_portal_guide.md), [`docs/customer_portal_guide.md`](./docs/customer_portal_guide.md) — Web portal guides
- [`docs/mobile_apps.md`](./docs/mobile_apps.md) & [`docs/mobile_app_testing_and_deployment.md`](./docs/mobile_app_testing_and_deployment.md) — Expo mobile app architecture & deployment
- [`docs/enterprise_iam_captcha.md`](./docs/enterprise_iam_captcha.md), [`docs/mfa_security_architecture.md`](./docs/mfa_security_architecture.md), [`docs/rbac_and_audit_logging.md`](./docs/rbac_and_audit_logging.md) — IAM, MFA, CAPTCHA, RBAC & audit logging
- [`docs/ai_platform_architecture.md`](./docs/ai_platform_architecture.md), [`docs/ai_agent_guide.md`](./docs/ai_agent_guide.md), [`docs/ai_engine_management.md`](./docs/ai_engine_management.md), [`docs/voice_ai_guide.md`](./docs/voice_ai_guide.md) — AI platform, agents & voice AI
- [`docs/google_business_profile_and_reviews.md`](./docs/google_business_profile_and_reviews.md), [`docs/integrations/google-business-and-ai-setup.md`](./docs/integrations/google-business-and-ai-setup.md), [`docs/social_media_publishing.md`](./docs/social_media_publishing.md) — GBP & social automation
- [`docs/crm_architecture.md`](./docs/crm_architecture.md), [`docs/enterprise_billing_architecture.md`](./docs/enterprise_billing_architecture.md), [`docs/billing_subscriptions_and_support.md`](./docs/billing_subscriptions_and_support.md), [`docs/registration_approval_subscription_guide.md`](./docs/registration_approval_subscription_guide.md) — CRM, billing & subscriptions
- [`docs/white_label_guide.md`](./docs/white_label_guide.md), [`docs/marketplace_guide.md`](./docs/marketplace_guide.md), [`docs/plugin_development_guide.md`](./docs/plugin_development_guide.md), [`docs/sdk_guide.md`](./docs/sdk_guide.md) — White-labeling, marketplace & SDK
- [`functionality/README.md`](./functionality/README.md) — Module-by-module functional documentation (`01` through `09`)
