## Feature Gates & Pricing – Implementation Plan

Last updated: **March 2, 2026** (backend wiring through Phase 3)

This document turns the capability‑driven model we discussed into a concrete implementation plan for Impactify. It is intentionally practical and scoped so we can ship in small, safe slices.

---

## 1. Objectives

- **Decouple features from plans**: Model **capabilities** first, then map plans → capabilities.
- **Centralize decisions**: Have **one place in the backend** that answers “does org X have capability Y?” for all APIs.
- **Keep UX simple**: In the UI, talk about **benefits and plans**, not internal capability codes.
- **Be migration‑friendly**: Make it easy to add/remove capabilities without breaking existing orgs.

---

## 2. Capability Model (What we will represent)

- **Core concepts**
  - **Capability code**: short, stable identifier, e.g. `workspace.core`, `dataroom.upload`, `billing.manage`, `ai.scoring`.
  - **Plan**: public offering (“Free”, “Growth”, “Scale”, “Enterprise”) with a **set of capabilities**.
  - **Org entitlement snapshot**: for each org, the **effective set of capabilities** and any **limits** (quotas, seats, etc.).

- **Initial capability set (first pass)**
  - **Workspace & profile**
    - `workspace.core` – access workspace home, profile, basic settings.
    - `workspace.readiness` – access readiness/profile status view.
  - **Data room**
    - `dataroom.view` – view documents.
    - `dataroom.upload` – upload new documents.
    - `dataroom.manage` – rename/delete documents & folders.
  - **Billing**
    - `billing.manage` – change plans, update payment methods.
  - **Growth / advanced**
    - `analytics.basic` – see basic workspace analytics (future).
    - `ai.scoring` – enable AI scoring / readiness insights (future).

These are intentionally small and composable; we can extend them later as more modules appear.

**Startup free vs paid (current rules)**

- **Startup – free**
  - `workspace.core`, `workspace.readiness`, `billing.manage`.
  - **Data room**: `dataroom.view` only → can see existing documents but **cannot upload or delete**.
  - **Advisor / consultant requests**: intended limit of **1 advisor request per month** (modeled today via `billing_plan_features.consultant_requests_per_month = 1` and will be enforced in a future advisor-engagement module).
- **Startup – pro / elite**
  - `workspace.core`, `workspace.readiness`, `billing.manage`.
  - `dataroom.view`, `dataroom.upload`, `dataroom.manage` → full data room control.
  - Future advanced capabilities like `analytics.basic`, `ai.scoring` are reserved for these tiers.

---

## 3. Data Model & Storage (Backend + DB)

### 3.1. Database schema (Supabase / Postgres)

Add new tables and views in Supabase migrations:

- **`billing_plans`**
  - `id` (PK, UUID or short text code like `growth`)
  - `name` (text)
  - `public_label` (text)
  - `stripe_price_id_monthly` (text, nullable)
  - `stripe_price_id_yearly` (text, nullable)
  - `is_active` (boolean, default true)

- **`capabilities`**
  - `code` (PK, text) – e.g. `dataroom.upload`
  - `description` (text)
  - `category` (text) – e.g. `workspace`, `dataroom`, `billing`, `ai`
  - `created_at` (timestamptz)

- **`plan_capabilities`**
  - `plan_id` (FK → `billing_plans.id`)
  - `capability_code` (FK → `capabilities.code`)
  - `is_enabled` (boolean, default true)
  - (PK: `plan_id`, `capability_code`)

- **`org_capabilities_overrides`**
  - `org_id` (FK → organizations table)
  - `capability_code` (FK → `capabilities.code`)
  - `is_enabled` (boolean) – can enable or disable relative to plan
  - `source` (text) – e.g. `support_override`, `trial`, `promo`, `manual_test`
  - `expires_at` (timestamptz, nullable)
  - (PK: `org_id`, `capability_code`)

- **`org_limits`** (optional v2)
  - `org_id`
  - `key` (e.g. `dataroom.max_documents`)
  - `value_int`
  - `value_text`

> **Outcome**: Plans define the default capability set; overrides can tweak entitlements on a per‑org basis.

### 3.2. Migration steps

1. Create new tables with migrations under `supabase/`.
2. Backfill **default plans** (e.g. `free`, `growth`) and capabilities with SQL seed data.
3. For existing orgs, set a **default plan mapping** (e.g. all current orgs → `growth` or a transitional plan).

---

## 4. Backend Capability Service (NestJS)

Implement a small, focused service in `impactis-server`:

- **`CapabilitiesService`**
  - `getCapabilitiesForOrg(orgId): Promise<Set<string>>`
    - Join `billing_plans` → `plan_capabilities` → `capabilities`.
    - Apply `org_capabilities_overrides`.
    - Optionally cache in Redis keyed by `org:{id}:capabilities`.
  - `hasCapability(orgId, capabilityCode): Promise<boolean>`
  - `getLimitsForOrg(orgId): Promise<Record<string, LimitValue>>` (later).

- **HTTP / controller surface**
  - Optionally expose read‑only endpoints for the client:
    - `GET /api/v1/orgs/:orgId/capabilities` → list of capability codes + metadata.
    - Only for authenticated users in that org.

- **Caching & invalidation**
  - Cache capability sets in Redis or in‑process with TTL.
  - Invalidate when:
    - Billing webhook updates subscription.
    - Manual capability override is changed.

---

## 5. Wiring Capabilities into Billing

Integrate the new model with the existing billing flows:

- **Plan mapping**
  - Map each Stripe price ID to a `billing_plans.id`.
  - On webhook `customer.subscription.updated`:
    - Resolve plan from Stripe price → update org’s `plan_id`.
    - Invalidate capability cache.

- **Diagnostics & admin tooling (later)**
  - Add an admin‑only view to see:
    - Org → plan → effective capabilities.
    - Active overrides and their sources.

---

## 6. Using Capabilities in APIs (Guards)

Introduce a reusable NestJS guard and decorator:

- **Decorator**
  - `@RequiresCapability('dataroom.upload')` on controller handlers.

- **Guard**
  - Uses `CapabilitiesService.hasCapability(orgId, code)`.
  - Returns 403 with a structured JSON payload if missing, e.g.:
    - `{ error: 'CAPABILITY_REQUIRED', capability: 'dataroom.upload', plan_hint: 'growth' }`

**Initial integration targets**

- `DataRoom` APIs
  - `view`: require `dataroom.view`.
  - `upload` / `delete`: require `dataroom.upload` / `dataroom.manage`.
- `Billing` APIs
  - `manage` endpoints: require `billing.manage`.

Start small, then extend to future modules.

---

## 7. Frontend Integration (Next.js client)

The goal is to keep the client simple and mostly **read‑only** about capabilities:

- **Fetching entitlements**
  - Add a lightweight `GET /workspace/capabilities` consumption in `impactis-client`:
    - Fetch effective capability codes for the current org.
    - Store them in a React context or per‑page hook.

- **UI behavior**
  - **Gating**:
    - Hide or disable buttons behind capability checks (e.g. “Upload document” requires `dataroom.upload`).
    - For missing capabilities, show an **upgrade CTA** instead of a hard error.
  - **Pricing page**:
    - Render the plan comparison table using the capability model:
      - For each plan, show which capabilities are included (translated into human‑friendly copy).
  - **Workspace surfaces**:
    - Readiness / Profile Status: if future AI features require `ai.scoring`, badge them as “Pro” and show an upgrade hint when not available.

The backend remains the source of truth; the client’s checks are for UX only.

---

## 8. New Feature Ideas Built on Capabilities

Once the foundation is in place, we can add value quickly by composing capabilities and limits:

- **Free trial / promo unlocks**
  - Temporarily enable `ai.scoring` or `dataroom.upload` for a subset of orgs via `org_capabilities_overrides`.
  - Attach `expires_at` so the capability auto‑turns off.

- **Per‑org “beta features”**
  - Introduce codes like `beta.new_dashboard`.
  - Toggle them on for design partners only.

- **Usage‑based tiers**
  - Combine `org_limits` with capabilities:
    - `dataroom.upload` + `org_limits.dataroom.max_documents`.
    - Higher plans simply raise the limit.

- **Enterprise custom bundles**
  - For `enterprise` plans, don’t hard‑code; instead allow:
    - `billing_plans.is_template = true`, with overrides defining the actual bundle.
    - This keeps the logic generic while sales can configure.

---

## 9. Rollout Plan (Phased)

**Phase 0 – Documentation & alignment (today)**
- Freeze this capability list and plan.
- Align naming between docs, backend, and pricing page.

**Phase 1 – Schema & seeds**
- Add migrations for `billing_plans`, `capabilities`, `plan_capabilities`, `org_capabilities_overrides`.
- Seed a minimal set of plans and capabilities covering current features.

**Phase 2 – Backend service & guards**
- Implement `CapabilitiesService`.
- Add `@RequiresCapability` decorator and guard.
- Wire capabilities into a small number of existing endpoints (Data Room + Billing).

**Phase 3 – Billing sync**
- Map Stripe products/prices to `billing_plans`.
- Update webhooks to update org plans and invalidate capability caches.

**Phase 4 – Client UX**
- Add a small client‑side capability fetch and context.
- Gate Data Room actions and Billing settings in the UI.
- Update the pricing section to be rendered from capability metadata (not hard‑coded checkmarks).

**Phase 5 – New features on top**
- Introduce at least one “Pro only” or “Growth only” feature gated by capabilities.
- Add optional overrides for trials / beta orgs.

Each phase is independently shippable and should come with small tests and a short doc update.

---

## 10. Open Questions / TODOs

- **Exact mapping of current plans → capabilities**:
  - Decide which capabilities are free vs. paid vs. enterprise‑only.
- **Admin tooling surface**:
  - Decide whether to build a simple internal admin UI now, or manage overrides via SQL early on.
- **Limits model**:
  - Confirm whether limits (counts, storage) will be modeled in this first iteration or deferred.

These can be refined as we start implementing; the key is that the model supports them without structural changes.

---

## 11. Current implementation snapshot (Impactify, dev)

- **Phase 0–1 (docs + schema)**
  - Capability model, plan mapping, and rollout strategy are documented here and linked from `PROJECT_OVERVIEW.md` / `ARCHITECTURE.md`.
  - Supabase migration `20260302080000_phase6_capabilities_foundation.sql` creates:
    - `public.capabilities`
    - `public.plan_capabilities`
    - `public.org_capabilities_overrides`
  - Seed data assigns capabilities to existing `billing_plan_catalog` rows for current startup workspace, data room, and billing features.

- **Phase 2 (backend service & guard)**
  - `CapabilitiesService` implemented in `impactis-server/src/capabilities`:
    - Reads effective capabilities from `org_current_subscription_plan_v1` → `plan_capabilities` → `capabilities`.
    - Applies `org_capabilities_overrides` (including `expires_at`).
    - Caches capability sets per org via `UpstashRedisCacheService` with a short TTL and exposes:
      - `getCapabilitiesForOrg(orgId)`
      - `hasCapabilityForOrg(orgId, capabilityCode)`
      - `invalidateCapabilitiesForOrg(orgId)`
  - `RequiresCapability` decorator and `CapabilitiesGuard` exist and are wired through `CapabilitiesModule` and `AppModule`.  
    - Guard expects an organization context (currently via `x-org-id` header or `orgId` param/query) and checks one or more capability codes via `CapabilitiesService`.
    - As of now, no controllers are yet annotated with `@RequiresCapability` — functional behavior is unchanged until we opt in per-endpoint.

- **Phase 3 (billing sync → capabilities)**
  - `BillingModule` imports `CapabilitiesModule`.
  - When subscription state changes, we now invalidate both workspace and capability caches:
    - **Manual plan changes** (`PATCH /billing/subscription`):
      - `BillingService.updateBillingSubscriptionForUser(...)` updates `org_subscriptions`, then calls:
        - `invalidateWorkspaceCachesForOrg(orgId)`
        - `CapabilitiesService.invalidateCapabilitiesForOrg(orgId)`
    - **Stripe webhook-driven changes** (test mode):
      - `BillingStripeService.applyStripeSubscriptionObject(...)` upserts `org_subscriptions` from Stripe events and then:
        - `invalidateWorkspaceCachesForOrg(orgId)`
        - `CapabilitiesService.invalidateCapabilitiesForOrg(orgId)`
  - In dev, this runs entirely against Stripe **test** environment; production Stripe configuration can reuse the same path later.

Phases 4–5 (client UX integration and new gated features) are not yet implemented and remain future work. 

