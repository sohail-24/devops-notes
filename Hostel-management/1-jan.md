# Hostel Management SaaS — Project Handover Document (Next Session)

**Document Path:** `docs/PROJECT_HANDOVER_NEXT_SESSION.md`  
**Last Updated:** 1 January 2027  
**Status:** Active Staging Deployment (`hostel-management-api-staging`) — Production Not Yet Activated

---

## Version / Update History

| Version | Date | Summary |
|---|---|---|
| **v1.0** | 1 January 2027 | Initial comprehensive handover consolidating all established project milestones (Stages 01–17F, Finance Ledger, Deposits, Announcements, Razorpay Fixes, and Migrations `0000`–`0014`) plus today's Cloudflare R2 6-document recovery, Phase 2B R2 storage architecture implementation, replacement-safety review, and Hostel-A Control DB quota reconciliation. |

---

## 1. Project Information

- **Project:** Hostel Management SaaS (Commercial multi-tenant B2B2C SaaS)
- **Active Project Directory:** `C:\Users\sohail\Downloads\test-projects\hostel-management`
- **Backup Project Directory:** **Unknown** (not confirmed in existing repository documentation or configuration)
- **Current Development Machine:** ASUS TUF Gaming A15 (Windows, PowerShell 5.1)
- **Current Git Branch:** `main`
- **GitHub Repository:** `https://github.com/sohail-24/hostel-management.git`

### Technology Stack
- **Frontend:** React 19, TypeScript 5.7, Vite 6, React Router 7, Tailwind CSS 4, Lucide React
- **Backend API:** Cloudflare Workers + Hono 4 (`worker/src/`), Wrangler 4 (`compatibility_date = "2026-11-01"`, `nodejs_compat`)
- **Database:** Neon PostgreSQL (`@neondatabase/serverless`) + Drizzle ORM (`drizzle-orm` / `drizzle-kit`)
- **Object Storage:** Cloudflare R2 (`HOSTEL_STORAGE` binding)
- **Payments:** Razorpay (per-hostel TEST/LIVE encrypted credentials in Control DB; server-side order creation, HMAC-SHA256 payment signature verification, and verified webhooks)
- **Email:** Resend (per-hostel encrypted API key; WhatsApp Business remains a non-operational future module)
- **Testing:** Vitest 5 (`worker/tests/`, 67 test files, 291 tests)

### Multi-Tenant Architecture
- **Option B — Database-per-Tenant:**
  - **Platform Control DB:** Dedicated Neon PostgreSQL database storing Super Master users, hostel registry, custom domains, subscription plans/entitlements, encrypted tenant DB URLs, encrypted per-hostel integration credentials, and `hostels.r2_quota_bytes` / `hostels.r2_used_bytes`.
  - **Independent Tenant DBs:** Each hostel has its own isolated Neon PostgreSQL project/database (57 tables across migrations `0000`–`0014`).
  - **Shared Cloudflare R2 Bucket with Tenant Prefixes:** Single bucket per environment (`hostel-management-storage` local Miniflare; `hostel-management-staging-storage` staging) using server-derived tenant-scoped object keys (`hostels/<tenantSlug>/...` and `<r2StoragePrefix>...`).
- **Active Staging Hostels & URLs:**
  - **Super Master Control Plane:** `https://master.s2prime.com`
  - **Hostel-A (`sohail-student-residency`, `Sohail Student Residency`):** `https://hostel-demo.s2prime.com`
  - **Staging Worker:** `hostel-management-api-staging`
  - **Staging R2 Bucket:** `hostel-management-staging-storage` (binding `HOSTEL_STORAGE`)
- **Authentication, Authorization & Tenant Resolution:**
  - Strict separation between Control Plane (`hm_platform_session`) and Tenant Plane (`hm_tenant_session`) sessions.
  - PBKDF2 password hashing, HttpOnly cookies, SHA-256 hashed CSRF tokens (`X-CSRF-Token`), and same-origin verification.
  - Hostname-based tenant resolution (`CUSTOM_DOMAIN` in staging/production; optional `/api/dev/hostels/:slug` in local dev only).
  - AES-256-GCM envelope encryption (`SECRET_MASTER_KEK_B64`, `SECRET_KEY_VERSION`) with strict tenant/provider AAD (`HOSTEL:<hostelId>:<kind>:<keyVersion>`).

---

## 2. Previous Completed Milestones (Established History)

All major prior milestones (documented across `docs/STAGE_*.md` and architecture reports) are completed and live on staging:

1. **Multi-Tenant Foundation & Onboarding (Stages 01–03D):**
   - Platform Control DB, independent Neon DB per hostel, Super Master authentication & hostel registry, custom domain verification, AES-256-GCM envelope encryption, dedicated-client PostgreSQL migration runner (90s migration timeout / 10s probe timeout), and Hostel Admin bootstrap.
2. **Subscriptions & Entitlements (Stages 05, 17A):**
   - Dynamic Plan Builder (Starter/Professional/Business/Enterprise), immutable plan versions, feature dependency enforcement, upgrade request workflow, and redesigned Hostel Admin Subscription & Plan UI.
3. **Rooms, Beds, Pricing & Student Management (Stages 04, 08, 10, 11, 16B, 17B):**
   - Buildings/floors/rooms/beds CRUD, simplified Create Room form, effective-dated tariffs, multi-bed allocation, interactive Student summary cards, and Bed Holds & Transfers hidden/redirected to Rooms & Accommodation.
4. **Public QR Admissions & Allocation Workflow (Stages 13, 17C–17E):**
   - Permanent & campaign QR codes, Aadhaar last-4 privacy compliance, automatic client-side photo compression, duplicate mobile warning with explicit admin override, clickable application rows, live bed price badges, bulk `listStudents()` optimization + partial-admission recovery (Cloudflare 50-subrequest budget fix), simplified Student Login Credentials card + collapsible Advanced Details, and notification bell auto-expansion.
5. **Finance, Anniversary Billing, Deposits & Unified Ledger (Stages 09–12, 16C–16D):**
   - Anniversary-based monthly billing (full agreed first-month rent, no calendar-month proration, month-end clamping/anchor restoration).
   - Complete Advance & Security Deposit system (refundable deposits vs non-refundable advances, partial/full collections, itemized deductions & refunds, Admin Finance collection UI).
   - Unified tenant account ledger across Financial Overview, Student Income, Expense Management (with recurring schedules, auto-close confirm modal, NaN fixes), and Profit & Loss.
   - Historical Hostel-A ledger reconciliation completed and verified.
6. **Student Portal, Razorpay Payments & Centralized Notifications (Stages 14–15, 17F + Recent Work):**
   - Read-only Student Profile with sanitized document downloads (`Content-Disposition` + `nosniff`).
   - Student Portal simplified to **Razorpay Only** for both Monthly Rent and Advance/Security Deposits (Student Cash & Bank Transfer request forms removed; Admin Finance Cash/Bank/UPI collection preserved).
   - Razorpay TEST credential validation hardening (rejects Key ID pasted as Key Secret, categorized 401/403/decryption/network errors) and Hostel-A Razorpay TEST mode verified & active (`ACTIVE` / `VERIFIED`).
   - Fixed Student Portal Razorpay `"Authentication is required."` 401 bug (`studentGuard` now runs before `requireCsrf` on all `/student/fees/...` POST routes).
   - Centralized Student Notifications unifying Announcements, Official Hostel Notices, Rent Payment updates, Advance Collections, and Deposit Refunds/Deductions (`referenceId`, category filters, per-student read/unread tracking).
   - Global 5-second auto-dismiss toast notification system and sanitized server-side 500 error logging in staging.
7. **Database Migrations Applied to Hostel-A (`sohail-student-residency`):**
   - All **15 migrations (`0000` through `0014_student_advance_payments_and_notifications`)** and all **57 expected tables** are applied and verified in Hostel-A's Neon DB.

---

## 3. Today's Completed Work — 1 January 2027

### A. Six-Document Recovery to Remote Staging R2

**Original Problem:**  
During local development on `2026-12-29`, `wrangler dev` used local Miniflare R2 storage (`hostel-management-storage`) while connected to the live Hostel-A Neon database. Local `bucket.put()` succeeded and recorded `storage_backend = 'R2'` (`private_blob_base64 = NULL`) in live Neon even though the objects were never uploaded to remote Cloudflare R2. Two later documents uploaded on staging (before R2 was bound) fell back to `TENANT_DB_PRIVATE` (`private_blob_base64`).

**Recovery Completed:**
- **Bucket:** `hostel-management-staging-storage` (Cloudflare Account `d7784de0249a31e0df763ff1d3c4fb39`)
- **Tenant:** `sohail-student-residency` (`hostels/sohail-student-residency/`)
- **Script:** `recover-hostel-a-6-docs.mjs` (in conversation scratch directory)
- All **6** Hostel-A `application_documents` records were uploaded to remote staging R2 under their exact original `object_key`s using verified binary bytes from the persistent Neon Base64 records (also independently confirmed identical to the 4 local Miniflare blobs):
  1. `189fd4b1-132e-4c6b-8846-74328a5ad36d` (`APP-202612-684847`)
  2. `fd816b2a-a174-4367-b4f7-9542af744066` (`APP-202612-859974`)
  3. `3d55a777-a85a-4ca2-94b8-61738c51010e` (`APP-202612-831062`)
  4. `39c82a8a-c598-4231-b8ba-b499993e0e37` (`APP-202612-116713`)
  5. `92d6848a-df83-4afc-a6b6-da7842535870` (`APP-202612-935521`) — updated transactionally from `TENANT_DB_PRIVATE` to `R2`, `private_blob_base64 = NULL`
  6. `f9aa3841-9273-4c8c-89a9-4841e3d60ffd` (`APP-202701-941800`) — updated transactionally from `TENANT_DB_PRIVATE` to `R2`, `private_blob_base64 = NULL`
- **Verification (all 6/6 passed independent remote `GET`):**
  - Exact size: **`153,844` bytes** each (`923,064` bytes total)
  - Exact SHA-256: `1a49e5aaa2cc382009e8b5bc77e9c57338bf1fb3799010da12052a79eb7599ad`
  - Final DB state: `storage_backend = 'R2'`, `private_blob_base64 = NULL`, original IDs and object keys preserved.

### B. Phase 2B Permanent R2 Storage Architecture Implementation

**Root Cause Addressed:**
1. Local Miniflare R2 could run against a live Neon DB, recording local-only files as remote R2 objects.
2. Missing R2 binding or upload errors silently fell back to Neon Base64 (`TENANT_DB_PRIVATE`).
3. `worker/wrangler.toml` lacked `[[env.staging.r2_buckets]]` (so `wrangler deploy --env staging` would wipe dashboard-only R2 bindings).
4. `hostels.r2_used_bytes` quota accounting was not wired to Admissions or Finance uploads/deletes.
5. Replacement uploads previously called `bucket.put()` before atomic quota reservation, risking overwriting a previous valid object if quota failed under concurrency.

**Implemented Changes:**
- Added explicit `[[env.staging.r2_buckets]]` (`binding = "HOSTEL_STORAGE"`, `bucket_name = "hostel-management-staging-storage"`) in `worker/wrangler.toml` (leaving local and production untouched).
- Environment-safe R2 policy (`assertSafeR2StorageEnvironment` + `isRemoteDatabaseUrl`):
  - Blocks local Miniflare R2 + remote/live DB unless `ALLOW_REMOTE_R2_IN_LOCAL === 'true'`.
  - Fails closed (`503 StorageUnavailableError`) in staging and production when `HOSTEL_STORAGE` is missing; removed silent Neon Base64 fallback.
- Tenant-scoped object-key validation (`buildHostelScopedPrefix` + `assertTenantObjectKeyOwnership`):
  - Validates `hostels/<tenantSlug>/` and `<r2StoragePrefix>` strictly against server-resolved `TenantContext` on upload, download, metadata, and delete; blocks cross-tenant access and traversal.
- Control DB quota store (`DrizzleControlStorageQuotaStore` + `computeReconciledR2UsageBytes`):
  - Atomic conditional SQL updates (`WHERE id = $1 AND r2_used_bytes + delta <= r2_quota_bytes`), idempotent retry & replacement delta accounting, and deduplicated reconciliation helper.
- **Reserve-before-write replacement safety:** Positive quota deltas are reserved **before** `bucket.put()` so a quota failure (including under concurrency) never overwrites or destroys a previous valid object; if `bucket.put()` fails, reserved quota is refunded; negative deltas apply only after `bucket.put()` succeeds.
- Database insert failure cleanup (`deleteObject` rollback in `admissions.service.ts` and `tenant-finance.ts`) and delete-before-decrement safety.
- Hardened Finance attachment download headers (`X-Content-Type-Options: nosniff` + sanitized `Content-Disposition`).

**Files Modified / Created in Phase 2A & 2B:**
- **Modified:**
  - `worker/wrangler.toml` (Phase 2A staging R2 binding)
  - `worker/src/app.ts`
  - `worker/src/modules/admissions/admissions.service.ts`
  - `worker/src/modules/routes/tenant-billing.ts`
  - `worker/src/modules/routes/tenant-finance.ts`
  - `worker/src/modules/storage/index.ts`
  - `worker/src/modules/storage/storage-keys.ts`
  - `worker/src/modules/storage/storage.service.ts`
  - `worker/src/types/context.ts`
- **Created:**
  - `worker/src/modules/storage/control-quota.store.ts`
  - `worker/src/modules/storage/storage-policy.ts`
  - `worker/tests/r2-storage-architecture-2b.test.ts`

### C. Automated Verification Results
- **Frontend typecheck (`npm run typecheck`):** **PASS**
- **Worker typecheck (`npm run worker:typecheck`):** **PASS**
- **Frontend production build (`npm run build`):** **PASS** (1,711 modules)
- **Full Worker test suite (`npm run worker:test`):** **PASS** — **67 / 67** test files passed, **291 / 291** tests passed (including dedicated regression tests for environment policy, tenant isolation, concurrent quota enforcement, deduplicated reconciliation, and reserve-before-write replacement safety preserving previous valid documents).

### D. Additional Two Pre-Existing R2 Objects (Unresolved)
- Two older objects dated **14 December 2026** exist in `hostel-management-staging-storage` under Hostel-A's prefix:
  1. JPEG, displayed size `268.33 KB` (folder `90a72595-91bb-4797-95e8-ab96252ebd6f/`, ends with `fb66618e-5036-463d-b523-64b2c20bff84-79084.jpg`)
  2. PNG, displayed size `246.03 KB` (folder `dc615537-aeb4-4cfa-91bc-e0ca0a903a2a/`, ends with `03972d05-582a-4a04-b2f2-c295d8bd0f54-Screenshot__138_.png`)
- A full read-only scan of all **57** Hostel-A public database tables found **zero** matching references.
- Their exact complete keys and individual exact byte counts were not retrieved via Wrangler CLI (which lacks `r2 object list`); bucket-level pre-recovery size was `514 kB`.
- Their exact origin remains uncertain (not declared definitively safe to delete). They were **not** deleted, moved, or modified.

### E. Control DB Quota Reconciliation (Completed for Hostel-A)
- **Hostel ID:** `b7719c4e-6c9d-43ce-bbb8-d63c1149912e` (`sohail-student-residency`)
- **Before:** `r2_used_bytes = 0`
- **After:** `r2_used_bytes = 923064` (verified via post-update Control DB readback at `2027-01-01T18:07:09.998Z`)
- **Quota:** `r2_quota_bytes = 1073741824` (1 GB)
- **Method:** `DrizzleControlStorageQuotaStore.setReconciledUsage()` (conditional tenant-scoped update; no other hostel affected).
- **Accounting Distinction:** `923,064` bytes reflects the 6 verified database-referenced application documents. The two older unreferenced R2 objects (`~514 kB`) remain in the bucket and were intentionally excluded from this DB-reference-based reconciliation; their ownership and accounting treatment remain unresolved.

---

## 4. Current Project Status

### Implemented
- Phase 2A staging R2 binding protection (`worker/wrangler.toml`).
- Six-document recovery to remote `hostel-management-staging-storage`.
- Phase 2B R2 storage architecture (env-safe policy, fail-closed staging/production, tenant-scoped key validation, Control DB quota store, reserve-before-write replacement safety, finance attachment hardening).
- One-time Hostel-A Control DB quota reconciliation (`r2_used_bytes = 923064`).

### Automatically Tested
- **67 / 67** Worker test files, **291 / 291** Worker tests passing.
- Frontend typecheck (`npm run typecheck`), Worker typecheck (`npm run worker:typecheck`), and Frontend production build (`npm run build`) all passing.

### User-Reported Deployment
- The user confirmed that Git push and Cloudflare **staging** deployment (`hostel-management-api-staging`) succeeded.
- **Production is NOT deployed** and remains disabled pending explicit approval.

### Manual Verification Still Pending
The deployed staging application workflow has not yet been confirmed through a complete end-to-end browser test:
1. Upload a **disposable** test document (e.g., an expense receipt attachment or disposable test admission) through the Hostel Admin portal on `https://hostel-demo.s2prime.com`.
2. Verify the new object appears in remote `hostel-management-staging-storage` under Hostel-A's tenant prefix.
3. Verify the Neon database records `storage_backend = 'R2'` (and `private_blob_base64 IS NULL` for admissions).
4. Download and open the document cleanly in the browser.
5. Delete the disposable test document through the application.
6. Verify the R2 object is deleted and `hostels.r2_used_bytes` returns accurately to `923064`.

> **Safety rule:** Do **not** modify or delete any of the six recovered Hostel-A documents during testing.

---

## 5. Important Technical Decisions (Do Not Reverse)

- **One Neon PostgreSQL project/database per hostel** + **separate Platform Control DB**.
- **Shared Cloudflare R2 bucket** per environment with **tenant-scoped object keys** (`hostels/<tenantSlug>/...` / `<r2StoragePrefix>`).
- **Tenant identity** is always derived from trusted server-side resolution (`TenantContext`), never client input.
- **No silent storage fallback:** Never silently fall back to Neon Base64 (`TENANT_DB_PRIVATE`) when R2 is required or fails.
- **Local development safety:** Never pair local Miniflare R2 with a live/remote tenant database unless explicitly opted into remote R2 (`ALLOW_REMOTE_R2_IN_LOCAL=true` with `wrangler dev --remote`).
- **Fail-closed staging & production:** Reject uploads with `503 StorageUnavailableError` if `HOSTEL_STORAGE` is unbound.
- **Preserve existing document IDs and object keys**; never alter historical financial or document records.
- **Quota accounting** must remain idempotent, concurrency-safe, and reserve-before-write (never overwrite an existing valid object before positive quota reservation succeeds).
- **No production deployment** or production R2/secret changes without explicit user approval.

---

## 6. Remaining Issues

1. **Manual Staging R2 Verification Pending:** End-to-end browser upload → R2 check → download → delete → quota return test on `https://hostel-demo.s2prime.com`.
2. **Two Older Unreferenced R2 Objects:** Dated 14 December 2026 (`268.33 KB` JPEG + `246.03 KB` PNG) under Hostel-A's prefix with zero DB references across 57 tables; ownership and accounting disposition remain unresolved.
3. **Production R2 & Deployment:** Dedicated production R2 bucket (`[[env.production.r2_buckets]]`) and production secrets/deployment have not been approved or configured yet.

---

## 7. Exact Next Development Milestone

**Next Milestone: Phase 2B — Live Staging Verification**

- **Objective:** Verify the deployed Phase 2B R2 storage architecture end-to-end on staging (`https://hostel-demo.s2prime.com`) using a disposable test file (upload → verify in remote R2 & Neon DB → download → delete → verify R2 deletion & `r2_used_bytes` returns to `923064`).
- **Priority:** High — code and automated tests (67/67 files, 291/291 tests) have passed and staging deployment is live; live staging verification is the final gate before closing Phase 2B.
- **Relevant Areas:**
  - `worker/src/modules/storage/storage.service.ts`
  - `worker/src/modules/storage/control-quota.store.ts`
  - `worker/src/modules/storage/storage-policy.ts`
  - `worker/src/app.ts`
  - `worker/src/modules/routes/tenant-finance.ts`
  - Existing admission document & finance attachment endpoints.
- **Key Risks to Avoid:**
  - Accidental modification/deletion of the 6 recovered Hostel-A documents.
  - Deleting the 2 older unreferenced R2 objects without explicit investigation/approval.
  - Testing with non-disposable student records or making production changes.
- **Do Not:** Rebuild Phase 2B, repeat the 6-document forensic recovery, touch the 6 original documents, change production configuration, or introduce unrelated features.

---

## 8. Antigravity Workflow & Operating Rules

- **Standard Cycle:** Understand requirement → Inspect only relevant existing code → Prepare one complete implementation prompt → Implement → Review output → Verify → Test locally → Document.
- **Git Rule:** The user handles **all Git operations personally**. Never instruct Antigravity to run `git add`, `git commit`, `git push`, `git reset`, or `git checkout`.
- **Approval Discipline:** Avoid unnecessary re-investigations or repeated approvals for read-only work. Always request explicit approval before destructive operations, live database migrations, Control DB quota writes, or production changes.

---

## 9. Local Testing & Verification Instructions

Verified against `package.json`, `worker/package.json`, and `scripts/dev-all.mjs`:

### Development Servers (from project root)
- **Frontend (Vite):** `npm run dev` → `http://localhost:5173/`
  - Super Master route: `http://localhost:5173/super-master`
- **Worker API (Wrangler on port 8787):** `npm run dev:api` (or `npm --prefix worker run dev`)
- **Combined Frontend + Worker:** `npm run dev:all` (runs `node scripts/dev-all.mjs`)

> **Important Local R2 Note:** Because local `worker/.dev.vars` points to a remote Neon DB, local file uploads are intentionally blocked by `assertSafeR2StorageEnvironment()` unless running against an isolated local DB or explicitly opting into remote R2 (`ALLOW_REMOTE_R2_IN_LOCAL=true` with `wrangler dev --remote`).

### Verification Commands (from project root)
- Frontend TypeScript check: `npm run typecheck`
- Worker TypeScript check: `npm run worker:typecheck`
- Full Worker test suite: `npm run worker:test`
- Production frontend build: `npm run build`
- Non-destructive staging Wrangler config check (from `worker/`): `npx wrangler deploy --dry-run --env staging`

### Staging URLs (Browser Verification)
- **Super Master:** `https://master.s2prime.com`
- **Hostel-A Admin & Student Portal:** `https://hostel-demo.s2prime.com`
  - Student Fees: `https://hostel-demo.s2prime.com/student/fees`
  - Admin Finance (Expense Receipt upload/download/delete test): `https://hostel-demo.s2prime.com/admin/finance`

*(Never place passwords, API keys, database connection strings, OAuth tokens, or `.dev.vars` contents in documentation, chat, or logs.)*

---

## 10. New ChatGPT Session Instructions

Paste the following verbatim when starting a new ChatGPT Mentor session:

> ChatGPT Mentor: Read this entire handover document and continue directly from the last completed milestone.
>
> Treat all documented completed work and decisions as established project history.
>
> Do not repeat completed investigations, audits or implementations.
>
> Do not ask me to repeat information already documented.
>
> Only inspect files when necessary for the next actual development task, or when a reported issue requires verification.
>
> First tell me our current status and the exact next development task. Then continue helping me build the project.
