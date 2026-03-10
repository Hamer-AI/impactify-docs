# Impactify Project Overview

This document summarizes the current platform features and code layout so feature changes can be made safely.

Last verified against code on **March 10, 2026**.

---

## Workspace Layout

```mermaid
flowchart LR
  subgraph workspace [impactify]
    docs[docs]
    client[impactis-client]
    server[impactis-server]
    db[postgres]
  end
  client -->|REST + JWT| server
  server -->|SQL via pg pool| db
```

| Area | Path | Role |
| --- | --- | --- |
| **Docs** | [docs/](.) | Architecture + migration playbooks |
| **Frontend** | [impactis-client/](../impactis-client/) | Next.js App Router, Better Auth, workspace UI |
| **Backend** | [impactis-server/](../impactis-server/) | NestJS v11 REST API (`/api/v1/*`), business logic, permissions |
| **DB/Migrations** | [supabase/](../supabase/) | SQL schema and migration source of truth (applied to local/remote Postgres) |

---

## Current Platform Features

### Shared (all org types)

- **Authentication**: Better Auth handles signup/login/session in `impactis-client`, backed directly by the same Postgres DB as NestJS.
- **Security (CAPTCHA)**: Cloudflare Turnstile is integrated via Better Auth's captcha plugin; `/auth/login`, `/auth/signup`, and password reset flows render a Turnstile widget and send the token in the `x-captcha-response` header for server-side verification.
- **API Auth**: `impactis-client` obtains a Better Auth access token and sends it as `Authorization: Bearer <token>` to the NestJS API; the backend validates it via JWKS and issuer config.
- Workspace identity + dashboard + settings snapshots (`/workspace/*` API).
- Organization identity management (name/location/logo/industry tags).
- Team invites, membership, and permission-role enforcement.
- Subscription and billing plans with current-plan snapshot.
- Session management (Better Auth `listSessions`, `revokeSession`, `revokeOtherSessions` surfaced in the Security → Active Sessions UI).

### Startup-specific

- **Startup Profile** section stores metadata/summaries in `startup_profiles`:
  - website, team overview, company stage, founding year, team size
  - target market, business model
  - traction/financial/legal summaries
- **Investor Data Room** section stores actual uploaded documents in `startup_data_room_documents`.
- **Readiness engine** is computed from profile completeness + required docs stored in `startup_profiles` + `startup_data_room_documents`.
- **Discovery post publishing gate** requires readiness eligibility from `startup_readiness` (`eligible_for_discovery_post`).
- **Readiness qualification rules** section shows live section score weights and missing steps from `startup_readiness.section_scores`.

### Billing and Stripe

- `GET /billing/plans`, `GET /billing/me`, `PATCH /billing/subscription`.
- Stripe hosted flows:
  - `POST /billing/stripe/checkout-session`
  - `POST /billing/stripe/portal-session`
  - `POST /billing/stripe/webhook`
- Backend Stripe integration uses official Stripe SDK (not raw REST fetch).
- Billing UI supports Stripe redirect feature-gate:
  - `BILLING_STRIPE_REDIRECTS_ENABLED`
  - fallback `NEXT_PUBLIC_BILLING_STRIPE_REDIRECTS_ENABLED`
- After checkout, settings page shows status via query:
  - `stripe=success`
  - `stripe=cancel`

### Admin

- `/api/v1/admin/readiness` is active (JWT + email allow-list via `ADMIN_USER_EMAILS`).
- Uses `organization_readiness_summary_v1` for cross-org readiness listing/filtering.

---

## Frontend (impactis-client)

- **Stack:** Next.js 16, React 19, Tailwind, Radix UI, Better Auth.
- **Auth/session:** Better Auth client (`authClient`) handles `/auth/*` pages and session, backed by Postgres (`auth` schema).
- **REST client:** `src/lib/api/rest-client.ts` with bearer token + GET ETag support.
- **App routes:** `/auth/*`, `/onboarding`, `/invite`, `/workspace` (profile/settings/preferences/help), `/admin`.
- **Workspace settings navigation (startup):**
  - Organization Identity
  - Subscription & Billing
  - Startup Profile
  - Discovery Post
  - Investor Data Room
  - Team Invites
  - Permission Rules
  - Readiness Qualification Rules
- **File uploads (current):**
  - Profile avatars: server action requests signed PUT URL from NestJS Files module, uploads to Cloudflare R2, and persists `avatar_url` from the returned public URL.
  - Organization logos: server action requests signed PUT URL from NestJS Files module, uploads to R2, and persists `logo_url`.
  - Startup data room docs: server action requests signed PUT URL from NestJS Files module, uploads to R2, and then calls `/startups/data-room/documents` to persist metadata into `startup_data_room_documents`.

---

## Backend (impactis-server)

- **Entry:** `src/main.ts`
  - global prefix `api`
  - URI versioning (`v1`)
  - validation pipe
  - CORS from `WEB_ORIGIN`
  - raw body enabled for webhook signature verification
- **Auth integration:**
  - Uses `BetterAuthJwtGuard` which validates Better Auth JWTs via JWKS (`BETTER_AUTH_JWKS_URL`) and issuer (`BETTER_AUTH_ISSUER`).
  - All workspace/billing/startups/organizations/profile controllers are protected by this guard; there is no Supabase Auth dependency in the backend.
- **AppModule imports:** auth-integration, workspace, organizations, profiles, startups, files, billing, sessions, cache, health, prisma/http.
- **Database access:** SQL-first via `PrismaService` (`pg` pool) and `schema.prisma` as the schema mirror.
- **Readiness:** `ReadinessModule` is imported via Workspace/Startups module dependencies and is active, backed by `startup_readiness` and `organization_readiness_summary_v1`.

---

## Database and Migration State

- **Canonical startup readiness view:** `public.startup_readiness`
- **Org summary readiness view:** `public.organization_readiness_summary_v1` this for administration 
- **Startup profile and data-room separation is complete:**
  - `startup_profiles` stores profile metadata/summaries only.
  - `startup_data_room_documents` stores uploaded files and diligence docs.
- **Legacy state removed:**
  - `startup_readiness_profiles` table dropped.
  - legacy pointer columns dropped from `startup_profiles`.
- **Storage source-of-truth hardening:**
  - `startup_data_room_documents.storage_bucket`
  - `startup_data_room_documents.storage_object_path`
  - `file_url` retained as compatibility field.

---

## Request Flow (Current)

1. User authenticates through Better Auth on the Next.js side.
2. Client obtains a Better Auth access token and sends it as `Authorization: Bearer <token>` to NestJS REST endpoints.
3. `BetterAuthJwtGuard` validates the token and attaches the user to the NestJS request context; services apply membership/role rules and capability gates.
4. For uploads, client requests signed PUT URLs from the NestJS Files module, uploads bytes directly to Cloudflare R2, and then persists metadata via startups/org/profile APIs.
5. For paid billing, client redirects to Stripe checkout; webhook sync updates local subscription data and capabilities.

---

## Known Gaps

- Engagements (startup–advisor workflow) is not implemented end-to-end yet; both backend `/engagements/*` APIs and the frontend flows will be added in a future phase.
- Capability-driven feature flags are partially implemented:
  - Data room uploads/deletes are gated by capabilities such as `dataroom.upload` and `dataroom.manage` plus a `data_room_documents_limit` feature row.
  - Some other feature gates still rely on implicit plan codes or membership role only.

---

## Where to Change What

| Goal | Where to change |
| --- | --- |
| New API endpoint | `impactis-server/src/*` controller/service/module registration |
| Workspace UI/flow | `impactis-client/src/app/workspace/**` + `src/modules/**` |
| Schema changes | new SQL migration in `supabase/migrations/` |
| Startup readiness rules | readiness SQL view migrations + `ReadinessRulesSection` copy/UX |
| Billing behavior | server `src/billing/*` + client settings actions/components |
| Upload provider strategy | client actions + server files module + storage migrations |

---

## Environment and Run

- **Client env (current):**
  - `NEXT_PUBLIC_IMPACTIS_API_URL`
  - `NEXT_PUBLIC_SITE_URL`
  - Better Auth public envs as needed by your Next.js Better Auth config (see `impactis-client/src/lib/auth.ts`).
  - Optional `NEXT_PUBLIC_BILLING_STRIPE_REDIRECTS_ENABLED`
  - Optional `NEXT_PUBLIC_TURNSTILE_SITE_KEY` (Cloudflare Turnstile site key used by auth pages).
- **Server env core:**
  - `PORT`
  - `WEB_ORIGIN`
  - `DATABASE_URL` (now pointing to Postgres, e.g. Docker `impactify-postgres` service)
  - `BETTER_AUTH_JWKS_URL`
  - `BETTER_AUTH_ISSUER`
- **Server feature env:**
  - `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`
  - Optional `BILLING_STRIPE_REDIRECTS_ENABLED`
  - Optional `ADMIN_USER_EMAILS`
  - Optional `UPSTASH_*` / `CACHE_*` (cache wiring remains but is effectively disabled in code).
  - Optional `TURNSTILE_SECRET_KEY` (Cloudflare Turnstile secret used by Better Auth captcha plugin).
- **Storage (R2) env:**
  - `R2_ACCOUNT_ID`
  - `R2_ACCESS_KEY_ID`
  - `R2_SECRET_ACCESS_KEY`
  - `R2_BUCKET_NAME`
  - `R2_PUBLIC_BASE_URL` (R2 public domain for the bucket, e.g. `https://pub-<id>.r2.dev`)
- **Run (local dev):**
  - Start Postgres: `docker compose -f docker-compose.postgres.yml up -d`.
  - Apply migrations against local Postgres.
  - Ensure Better Auth config points at the same Postgres (`DATABASE_URL`) used by NestJS.
  - `npm run dev` in both `impactis-client` and `impactis-server`.



### Capability and Plans Model

Impactis separates **who an organization is** from **what it can do**.

- **Identity**: `organization.type` (`startup`, `investor`, `advisor`) plus verification status and basic profile.
- **Capabilities**: named permissions such as those defined in `docs/FEATURE_GATES_IMPLEMENTATION_PLAN.md` (e.g. `workspace.core`, `dataroom.upload`, `billing.manage`).
- **Plans**: commercial bundles that assign capabilities; they never drive business logic directly.

Core principles:

1. **Identity ≠ Capabilities**  
   Org type and verification describe the organization. Capabilities describe power. We never hard‑code behavior off `organization.type` or plan code where a capability is appropriate.

2. **Capabilities are the source of truth**  
   Every privileged action answers one question:  
   _“Does this organization have the capability to perform this action?”_  
   Not “what plan are they on?” or “what role are they?” Controllers and services read a capability key.

3. **Plans assign power, they don’t implement it**  
   Plans are commercial packaging. The billing system maps a plan + usage to a set of capabilities for the organization. Controllers do not branch on `plan_code`; they branch on capabilities.

4. **Capabilities are persisted per organization**  
   Resolved capability state is stored at the organization level (e.g. in `org_capabilities`). When billing or promotions change, we update this state once instead of recomputing permissions on every request.

5. **Permissions are enforced at the backend boundary**  
   Frontend gating is for UX only. All critical APIs enforce capabilities on the server; if a capability is not granted, the operation does not execute, regardless of the client UI.

6. **Qualification is separate from monetization**  
   Readiness / eligibility (e.g. scores from `startup_readiness`) and payment (billing) are independent inputs. The capability layer can represent:
   - Qualified but unpaid,
   - Paid but not qualified,
   and controllers behave accordingly.

7. **Designed for future flexibility**  
   Because capabilities are data, we can later support:
   - Enterprise overrides and custom bundles,
   - Time‑boxed feature unlocks,
   - Region‑specific restrictions,
   - Usage‑based caps and promotions,
   without changing core controller logic.

In short:

> Identity defines structure.  
> Capabilities define power.  
> Plans assign power.  
> The backend enforces power.  

For the concrete schema, capability list, and rollout phases see `docs/FEATURE_GATES_IMPLEMENTATION_PLAN.md`.