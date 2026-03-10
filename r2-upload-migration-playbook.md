# Cloudflare R2 Upload Migration Playbook

## Goal
Optionally move file uploads from Supabase Storage to Cloudflare R2 with minimal risk.

This document is a migration plan. Current production code uploads startup readiness/data-room and logo/avatar assets to Supabase Storage.

## Non-Negotiable Rules
- Keep Supabase Auth as-is.
- Keep business authorization in NestJS.
- Do not proxy large file bytes through NestJS.
- Use NestJS to authorize and issue signed upload URLs.

## Current State (as of March 2, 2026)
- `startup evidence/documents` (including pitch deck, financial doc, legal doc and diligence docs): uploaded by client server actions to Supabase Storage bucket `startup-data-room-assets`.
- `organization logo`: uploaded by client server actions to Supabase Storage bucket `organization-logos`.
- `profile avatar`: uploaded by client server actions to Supabase Storage bucket `profile-avatars`.
- `FilesModule` R2 signed URL endpoints exist, but current workspace actions do not use them.

## Target State
- All business uploads use NestJS `FilesModule` signed URL endpoints.
- Client does not call `supabase.storage.from(...).upload(...)` for domain assets.
- Upload ownership and file validation are centralized in NestJS.
- URLs persisted in DB point to R2 (public CDN URL or signed GET strategy).

## Migration Scope (Phase 1)
- Migrate startup readiness/data-room upload path to R2.
- Migrate `organization logo` upload path to R2.
- Migrate `profile avatar` upload path to R2.

## API Contracts to Add (NestJS)
- `POST /api/v1/files/organizations/logo/upload-url`
- `POST /api/v1/files/profiles/avatar/upload-url`

Request body:
- `orgId` or `userId` (UUID)
- `fileName` (string)
- `contentType` (MIME)
- `contentLength` (bytes)

Response body:
- `success` (boolean)
- `message` (nullable string)
- `uploadUrl` (nullable string)
- `publicUrl` (nullable string)
- `objectKey` (nullable string)

Validation rules:
- Organization logo: max `2MB`, MIME in `jpeg/png/webp/gif/svg`.
- Profile avatar: max `2MB`, MIME in `jpeg/png/webp/gif/svg`.
- Reject unknown MIME and oversize early in backend.

## Client Changes to Plan
- Replace `supabase.storage` upload in:
  - `impactis-client/src/app/workspace/settings/actions.ts` for organization logo.
  - `impactis-client/src/app/workspace/profile/actions.ts` for profile avatar.
- Keep current form validation UX.
- Replace object removal logic:
  - During transition, remove old Supabase objects only when old URL is Supabase-style.
  - Add R2 deletion endpoint later if strict cleanup is required.

## Optional Data Model Hardening
Current DB stores URL fields (`logo_url`, `avatar_url`) only. That works, but cleanup/audit is weaker.

Recommended (later):
- Add metadata columns for each file reference:
  - `storage_provider` (`supabase` or `r2`)
  - `object_key`
  - `content_type`
  - `size_bytes`

Benefit:
- Safe deletes and deterministic provider migration.

## Rollout Plan
1. Add new files endpoints in `impactis-server/src/files`.
2. Enable R2 upload from client for logo/avatar behind a feature flag.
3. Test uploads in local and staging.
4. Enable in production.
5. Backfill old Supabase files to R2 in batches.
6. Stop writing new files to Supabase buckets.
7. Remove Supabase Storage cleanup code paths.

## Backfill Strategy (Later)
- Export rows with `logo_url` and `avatar_url` that still point to Supabase Storage.
- Copy object bytes from old URL source to R2 object keys.
- Update DB URLs to R2.
- Keep idempotent script with resume support.
- Run in small batches and log success/failure per object.

## Operational Checklist
- R2 env configured in server:
  - `R2_ACCOUNT_ID`
  - `R2_ACCESS_KEY_ID`
  - `R2_SECRET_ACCESS_KEY`
  - `R2_BUCKET_NAME`
  - `R2_PUBLIC_BASE_URL`
- CORS policy allows upload from app origin.
- Signed URL expiration short (`10-15` minutes).
- Size and MIME checks enforced in backend.
- Request logs enabled for visibility during rollout.

## Definition of Done
- Organization logos upload to R2 only.
- Profile avatars upload to R2 only.
- No runtime `supabase.storage.from(...).upload(...)` calls remain for domain files.
- Existing users can still view old assets.
- New uploads use R2 URLs consistently.
