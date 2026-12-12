# Hostel Management SaaS --- Project Handover & Next Session Preparation

**Document:** `docs/PROJECT_HANDOVER_NEXT_SESSION.md`\
**Version:** 1.0\
**Last updated:** 12 December 2026\
**Project status:** Stage 16 --- Cloudflare staging deployment and
custom-domain tenant routing verified in browser; next priority is
UI/design refinement, followed by Razorpay and notifications.

> **Evidence discipline:** This handover separates implementation,
> automated verification, browser verification, deployment, and pending
> work. A passing test suite does not by itself prove a live integration
> works. Where exact deployment identifiers, account settings, or
> credentials were not supplied, they are explicitly left unconfirmed.

------------------------------------------------------------------------

## 1. Project information

### 1.1 Project directories

-   **Project A --- active source of truth:**\
    `/Users/sohal/Downloads/testing-project/hostel-management`
-   **Project B --- backup only:**\
    `/Users/sohal/Downloads/testing-project/git-repos/hostel-management`

Work only in Project A. Do not modify, merge from, or copy files from
Project B unless the user explicitly asks.

### 1.2 Technology stack

-   Frontend: React 19, Vite 7, TypeScript, Tailwind CSS.
-   Backend/API: Hono, tRPC and Worker API routes.
-   Runtime/deployment: Cloudflare Workers.
-   Database: Neon PostgreSQL, Drizzle ORM.
-   Object/file storage: Cloudflare R2.
-   Planned integrations: Razorpay, Resend email, WhatsApp Business
    Cloud API.
-   Development environment: macOS, Node.js/npm, local Vite frontend and
    local Wrangler Worker.

### 1.3 Multi-tenant architecture --- established decision

The platform has three roles:

1.  **Super Master** --- controls the SaaS platform and hostel registry.
2.  **Hostel Admin** --- manages one hostel.
3.  **Hostel Student** --- uses the student portal for their own account
    and information.

The architecture is intentionally isolated:

-   A separate **Platform Control Database** stores platform-level
    information such as hostel registry, domain-to-hostel mapping,
    database/secret references, subscriptions, integration status and
    audit records.
-   Each hostel has its **own independent Neon PostgreSQL
    project/database**.
-   This is the selected Option B / manual Neon provisioning
    architecture. Do not redesign it into one shared tenant database.
-   Cloudflare R2 is intended for centralized file/object storage, with
    access controlled by the application.
-   Each hostel can use its own custom domain.
-   Super Master controls platform-level Google OAuth and WhatsApp
    integration configuration, according to the previously established
    decisions.
-   Super Master provisions hostel records and database connection
    information; the actual database connection details must remain
    protected and must never be exposed to the frontend or logs.

### 1.4 Authentication and authorization

Established account lifecycle:

-   Super Master bootstrap is performed through Worker-side
    environment/secrets. It must be one-time, idempotent, fail safely if
    already initialized, and never expose credentials in frontend code
    or logs.
-   Super Master creates Hostel Admin accounts.
-   Hostel Admin creates/manages student accounts through the hostel
    workflow.
-   Student Code is the student login username.
-   First login requires a password change; relevant session revocation
    and authorization protections have been implemented in earlier
    milestones.
-   Admin and student authentication data belongs to the respective
    hostel's independent Neon database, not the Platform Control
    Database.
-   Tenant APIs must resolve the current tenant from the verified custom
    domain and authenticated tenant context. Never trust a
    client-supplied tenant slug as a production tenant selector.

### 1.5 Known deployed domains and Worker

Domains used in the current staging setup:

-   Super Master: `https://master.s2prime.com`
-   Hostel demo custom domain: `https://hostel-demo.s2prime.com`
-   Staging Worker name shown in Cloudflare:
    `hostel-management-api-staging`
-   The Cloudflare dashboard previously showed the Worker connected to
    the GitHub repository `sohail-24/hostel-management`, with
    deployments from `main`.

The exact current Worker route/binding configuration and deployed commit
hash should be checked in Cloudflare if needed; they were not included
in the latest browser screenshot.

------------------------------------------------------------------------

## 2. Previous work and completed milestones

The project has a substantial implementation history. The following is
the established project history from prior handover notes and
development sessions.

### 2.1 Platform foundations and architecture

-   Multi-tenant SaaS architecture defined around Super Master, Hostel
    Admin and Hostel Student.
-   Separate Platform Control Database and independent Neon project per
    hostel.
-   Manual Neon provisioning selected.
-   Centralized R2 storage selected for files/documents.
-   Custom-domain tenant routing and local slug-based development
    routing established.
-   Secret management and encrypted database connection references
    designed to keep Neon URLs and keys out of frontend code.
-   Local development strategy established as approximately 70% local
    development and 30% production integration.

### 2.2 Super Master portal and hostel registry

Implemented across previous milestones:

-   Super Master portal and control-plane navigation.
-   Hostel registry and hostel database registration workflow.
-   Platform database health/connection monitoring.
-   Individual hostel database health checks.
-   Custom-domain management and verification workflow.
-   Subscription/platform management areas.
-   Integrations and secrets management areas.
-   Platform audit area.
-   Super Master account bootstrap design and controls.

### 2.3 Hostel Admin portal and operations

Previously implemented:

-   Hostel Admin portal and dashboard.
-   Admissions & QR workflow, including application intake, review,
    correction/rejection/approval flow, document handling, and
    allocation.
-   Building/floor/room/bed accommodation management.
-   Student directory and resident management.
-   Bed holds and transfers.
-   Fee plans, billing, invoices and finance areas.
-   Financial reports and notifications UI areas.
-   Subscription/plan UI areas.
-   Accommodation pricing rules, including PER_BED/PER_ROOM pricing
    basis and safe handling of existing student price snapshots.
-   Pro-rata transitions and fee override workflows.

### 2.4 Student portal

Previously implemented:

-   Student authentication and portal.
-   Student dashboard.
-   Student profile page.
-   Student profile edit flow for permitted personal information.
-   Profile details and submitted information display.
-   Deep-link navigation and browser back/forward handling.
-   Immediate portal header refresh after profile name update.
-   Deterministic linked application selection.
-   Safe file download filename handling, including ASCII fallback and
    RFC 5987 Unicode filename support.

### 2.5 Admission and pricing fixes

Previously addressed:

-   Newly created accommodation not appearing in Admissions & QR because
    rooms with `building_id = null` were excluded from allocation
    matching.
-   Allocation option refresh issue.
-   Pricing basis and room/bed pricing requirements.
-   Existing student pricing protection and snapshot behavior.
-   Billing repository/service implementation issues found during
    earlier changes.
-   A tenant schema mismatch involving the `pricing_basis` column was
    previously identified. A migration was prepared but had not been
    confirmed as applied to the affected tenant database at that time.
    See Section 6 before any migration work.

### 2.6 Stage 15 --- Student Profile Final Polish

Recorded as completed in the previous handover:

-   Profile deep-link and browser history behavior.
-   Header update after profile name changes.
-   Stable linked-application query selection.
-   Safe download filename handling.

Reported verification at that milestone:

-   `npm run typecheck` passed.
-   `npm run worker:typecheck` passed.
-   `npm run build` passed.
-   `npm run worker:test` passed: 36/36 test files, 144/144 tests.

Report: `docs/STAGE_15_STUDENT_PROFILE_FINAL_POLISH_REPORT.md`.

------------------------------------------------------------------------

## 3. Today's completed work --- 12 December 2026

Today's work focused on Cloudflare staging, custom-domain entry routing,
and fixing tenant API routing after login.

### 3.1 Host-aware root entry routing

**Problem:** The root route `/` previously rendered the Super Master
login page regardless of the incoming hostname. A hostel custom domain
must not display the Super Master login page.

**Implementation reported by Antigravity:**

-   Added `GET /api/entry`, protected by the domain resolver.
-   The endpoint identifies the request as:
    -   `CONTROL_PLANE` for configured platform hosts, such as
        `master.s2prime.com`.
    -   `TENANT_PLANE` for verified active hostel custom domains, such
        as `hostel-demo.s2prime.com`.
-   Unknown, unverified or suspended hosts fail closed.
-   Added a frontend root-entry resolver that waits for host
    classification before rendering the correct login page.
-   Control-plane hosts show Super Master login.
-   Tenant-plane hosts show Hostel Admin login.
-   Unknown/unverified/suspended domains show a safe unavailable page.
-   Direct routes such as `/student`, `/admin/login`, `/student/login`
    and `/super-master/login` were preserved.
-   Added tests for configured domains, future tenant domains,
    unknown/unverified host rejection, plane isolation and root entry
    behavior.

**Files reported as changed in this implementation batch:**

1.  `src/app/router.tsx`
2.  `src/features/entry/root-entry-page.tsx` --- created
3.  `src/lib/auth-api.ts`
4.  `worker/src/app.ts`
5.  `worker/tests/host-entry-routing-16.test.ts` --- created
6.  `worker/tests/root-entry-03d2.test.ts`

**Automated verification reported:**

-   `npm run typecheck`: passed.
-   `npm run worker:typecheck`: passed.
-   `npm run build`: passed.
-   `npm run worker:test`: 37/37 test files, 147/147 tests passed.

### 3.2 Tenant API routing bug after Admin/Student login

**Problem:** The Super Master database health screen reported the hostel
database as connected, and tenant authentication requests were
succeeding. However, the Admin workspace displayed:

`Development path-based tenant routing is disabled in this environment.`

The issue was not a demonstrated Neon connectivity failure. Antigravity
traced it to frontend API prefix selection.

On custom-domain routes such as `/admin` and `/student`,
`useParams().hostelSlug` is undefined. The old code fell back to
`session.tenant?.tenantSlug`, which changed the API path to
`/api/dev/hostels/sohail-student-residency/...`. Staging correctly
rejects these development-only paths with `403 DEV_ROUTING_DISABLED`.

**Fix implemented:**

-   Removed the session tenant slug fallback for API prefix selection.
-   The explicit route parameter is now passed to the API clients.
-   Custom-domain routes have no slug route parameter and therefore use
    `/api/tenant/...`.
-   Local development routes `/hostel/:hostelSlug/admin` and
    `/hostel/:hostelSlug/student` still have an explicit slug and
    continue using `/api/dev/hostels/:hostelSlug/...`.
-   Public registration URL construction also has tests for both cases.
-   Student and Admin pages received the same routing correction.

**Files reported as changed in this implementation batch:**

1.  `src/features/hostel-admin/admin-portal-page.tsx`
2.  `src/features/student/student-portal-page.tsx`
3.  `worker/tests/host-entry-routing-16.test.ts`

**Tests added/updated:**

-   `getTenantApiPrefix(undefined)` returns `/api/tenant`.
-   `buildPublicActionUrl('/register/tok-1', undefined)` returns
    `/register/tok-1`.
-   `getTenantApiPrefix('sohail-student-residency')` returns
    `/api/dev/hostels/sohail-student-residency`.
-   `buildPublicActionUrl('/register/tok-1', 'sohail-student-residency')`
    returns `/hostel/sohail-student-residency/register/tok-1`.
-   Staging rejects development tenant paths with
    `403 DEV_ROUTING_DISABLED`.
-   Custom-domain tenant session endpoints resolve through the tenant
    plane.

**Automated verification reported after this fix:**

  Command                      Reported result
  ---------------------------- ----------------------------------------
  `npm run typecheck`          Passed (exit 0)
  `npm run worker:typecheck`   Passed (exit 0)
  `npm run build`              Passed (exit 0)
  `npm run worker:test`        37/37 test files; 148/148 tests passed

No database migrations, schema changes, database writes, secrets changes
or Cloudflare configuration changes were reported as part of this
frontend routing fix.

### 3.3 Cloudflare staging and DNS/browser verification

The user reported that DNS was resolved today and the site was deployed
to Cloudflare. Browser screenshots provided evidence of the following:

-   `master.s2prime.com/super-master` loaded the Super Master portal
    after the host-aware entry routing work.
-   The Super Master control-plane screen showed the Platform Control
    Database as **CONNECTED**.
-   The Super Master database dashboard showed the registered hostel
    "Sohail Student Residency" as verified and connected.
-   The Admin portal at `hostel-demo.s2prime.com/admin` loaded the
    Financial Overview & Billing Reports page.
-   The Admin financial screen displayed actual-looking tenant metrics,
    including invoiced and collected revenue, billing-cycle breakdown
    and resident counts. This is browser evidence that the Admin
    workspace loaded data after the API prefix fix.
-   The Admin portal was previously displaying `DEV_ROUTING_DISABLED`;
    the latest screenshot shows the financial dashboard instead,
    indicating that this reported issue is resolved in the deployed
    browser environment.

**Important distinction:** This confirms the visible pages and displayed
data in the screenshots. It does not prove every Admin API, every
student feature, every R2 object operation, or every external
integration has been tested end-to-end.

### 3.4 R2 status --- not confirmed

During today's Cloudflare setup discussion, the user reported that the
R2 binding no longer appeared in the Worker dashboard. A screenshot of
the Worker overview showed `Bindings 0`. No later evidence in the
current session confirms that the R2 bucket binding was restored or that
uploads/downloads work in the deployed Worker.

Treat R2 production/staging binding and file operations as **pending
verification**, not completed.

### 3.5 Database changes today

No database migrations or schema changes were reported for today's
host-entry or tenant API routing fixes. The work was application routing
and tests.

------------------------------------------------------------------------

## 4. Current project status

### 4.1 Implemented

-   Multi-tenant architecture and role separation.
-   Platform Control DB and separate hostel Neon DB architecture.
-   Super Master, Admin and Student portal foundations.
-   Admissions, accommodation, student, billing and profile workflows
    from prior milestones.
-   Host-aware root entry routing.
-   Custom-domain tenant API prefix correction.
-   Local development slug-based API routing preserved.
-   Cloudflare staging deployment setup and custom-domain routing work.

### 4.2 Automated tests

Latest reported automated verification for the tenant API routing fix:

-   Frontend typecheck: passed.
-   Worker typecheck: passed.
-   Production frontend build: passed.
-   Worker tests: 37/37 files and 148/148 tests passed.

These results were reported by Antigravity. The full terminal logs were
not included in the latest handover request, so retain the reported
results rather than claiming independent execution in this ChatGPT
session.

### 4.3 Manually tested in browser

Evidence from user-provided screenshots:

-   Super Master portal opened on `master.s2prime.com`.
-   Platform Control DB displayed CONNECTED.
-   Hostel registry showed "Sohail Student Residency" verified and
    connected.
-   Admin portal opened on `hostel-demo.s2prime.com/admin`.
-   Financial Overview & Billing Reports loaded and displayed metrics
    after the routing fix.
-   User confirmed the DNS work was resolved and the deployed site was
    working.

### 4.4 Deployed

-   Cloudflare Worker shown in dashboard as
    `hostel-management-api-staging`.
-   GitHub repository shown as `sohail-24/hostel-management`.
-   Deployment source shown as `main`.
-   Custom domains were used successfully in the browser.

The exact deployed commit SHA after the latest routing fix is not
recorded in the supplied evidence. Confirm it from Cloudflare
Deployments or Git before relying on it.

### 4.5 Pending verification

-   Student custom-domain login and portal end-to-end after the latest
    fix.
-   Full Admin workflow checks beyond the financial dashboard.
-   R2 binding, upload, download and access isolation.
-   Staging-specific Neon/control DB configuration and tenant DB
    connection behavior under all relevant workflows.
-   Email delivery via Resend.
-   Razorpay test-mode payment flow.
-   WhatsApp integration.
-   Production readiness, monitoring, backup/restore and security
    review.
-   Confirm the final deployed commit SHA.

------------------------------------------------------------------------

## 5. Important technical decisions and constraints

These are established decisions. Do not silently change them.

### Architecture and tenancy

-   Keep one separate Neon database/project per hostel.
-   Keep the Platform Control Database separate from hostel databases.
-   Continue manual Neon provisioning.
-   Keep centralized R2 storage for documents and images, with
    tenant-safe object access.
-   Use custom domains for tenant identification in deployed
    environments.
-   Use explicit `/hostel/:hostelSlug/...` paths only for local
    development routing.
-   Never enable development path-based tenant routing in staging or
    production.
-   Do not use a session-provided tenant slug to choose a deployed
    tenant API path.

### Hosting and development

-   Cloudflare Workers is the selected backend runtime/deployment
    platform.
-   Neon is the selected PostgreSQL provider.
-   R2 is the selected object storage.
-   Use existing `main` branch. The user does not want extra Git
    branches.
-   Work only in Project A.
-   Keep approximately 70% of development local and 30% production
    integration where practical.
-   Do not deploy automatically from an implementation prompt; review
    first.

### Security and data safety

-   Never put secrets, Neon URLs, API keys, passwords or tokens in
    source code, frontend bundles, screenshots, prompts or logs.
-   Do not ask the user to paste secrets into chat.
-   Do not run database migrations or modify production data without
    identifying the target DB, checking backup/recovery safety, and
    obtaining explicit user approval.
-   Staging should use staging resources and staging secrets, not
    production data.
-   Fail closed for unknown, unverified or suspended custom domains.
-   Preserve control-plane/tenant-plane isolation.
-   Keep Super Master credentials and platform secrets server-side.

### Product and UI

-   Mobile-first responsive design is a primary requirement, especially
    for students.
-   Preserve existing implemented features and business rules.
-   Prefer targeted improvements over broad redesigns that risk working
    workflows.
-   Do not rebuild features already implemented and verified.

------------------------------------------------------------------------

## 6. Remaining issues, risks and unresolved items

### 6.1 R2 binding and storage validation

A previous Worker overview screenshot showed zero bindings. R2 had
previously been connected successfully, but its current deployed binding
is not confirmed.

Next time R2 work is undertaken:

1.  Inspect the current staging Worker bindings in Cloudflare.
2.  Confirm the intended staging bucket name and binding name.
3.  Ensure staging does not accidentally inherit or use a
    local/production bucket.
4.  Verify Worker environment binding configuration.
5.  Test upload, retrieval and deletion using non-sensitive test files.
6.  Verify tenant isolation and authorization around object keys.

Do not assume R2 is fixed just because the portal loads.

### 6.2 Earlier tenant schema migration issue

A previous issue was identified for tenant `sohail-student-residency`:

-   Drizzle expected a `pricing_basis` column that was absent from one
    tenant database.
-   Migration `0005_room_pricing_basis` had been prepared.
-   At that time, it had not been confirmed as applied to the affected
    tenant DB.
-   The Worker had a schema-health guard intended to turn missing-schema
    errors into a safe `TENANT_SCHEMA_OUTDATED` response.

The current Admin financial dashboard loading is positive evidence, but
it does not prove every page that queries the affected schema is
correct. Before applying any migration, inspect the actual current
schema state and backup/recovery status. Never blindly rerun or apply
migrations.

### 6.3 Student portal verification

The same API routing fix was applied to `StudentPortalPage`, but a
current browser screenshot of the student custom-domain flow was not
supplied. Verify student login, dashboard, profile and relevant APIs
after deployment.

### 6.4 External integrations

-   Razorpay: not yet confirmed integrated end-to-end.
-   Resend email: planned next.
-   WhatsApp Business Cloud API: planned.
-   Do not claim these integrations are live until credentials are
    configured securely and test transactions/messages are verified.

### 6.5 Deployment details not recorded

-   Exact latest deployed commit SHA.
-   Exact current Cloudflare environment variable values (do not record
    secrets).
-   Exact staging R2 bucket binding state.
-   Exact staging Neon database identities and migration state.

Do not guess these values.

------------------------------------------------------------------------

## 7. Exact next development step

### Next milestone: Stage 17 --- UI/Design Refinement and Razorpay Test-Mode Planning

The user has explicitly said that starting tomorrow the focus will move
to design, Razorpay, email and other integrations. Begin with the design
requirements the user chooses, then implement Razorpay in a controlled
test-mode milestone.

**Recommended immediate first task:** Ask the user which specific page
or workflow they want to improve visually first. Do not launch a broad
UI audit or start redesigning the whole SaaS without a selected target.

### Stage 17A --- UI/design refinement

Objective:

-   Improve the selected screens while preserving current behavior and
    architecture.
-   Maintain mobile-first responsiveness.
-   Keep separate Super Master, Admin and Student experiences.
-   Preserve the current tenant routing behavior and API clients.
-   Do not alter billing or admission business rules as part of
    visual-only work.

Likely areas/files depend on the page selected. Inspect only that page's
existing component, its directly related styles/components, and relevant
tests. Do not assume file names before inspecting the selected page.

Risks:

-   Breaking responsive layouts.
-   Accidentally changing API calls or authentication behavior during
    visual work.
-   Regressing tenant isolation or role-specific navigation.
-   Changing billing/admission calculations while attempting UI polish.

### Stage 17B --- Razorpay test-mode integration

Objective:

-   Implement a safe end-to-end payment flow using Razorpay test mode
    first.
-   Keep payment verification server-side.
-   Validate webhook authenticity and idempotency.
-   Record payment state consistently in the correct hostel tenant
    database.
-   Prevent duplicate payment processing and incorrect invoice
    settlement.
-   Keep production keys and live mode disabled until explicit approval.

Dependencies to inspect when this milestone begins:

-   Existing billing/invoice/payment services and repository.
-   Existing per-hostel integration/secret configuration.
-   Current Worker API route structure.
-   Existing payment gateway configuration UI and audit trail.
-   Current invoice and payment state model.
-   Razorpay's current official API and webhook documentation at
    implementation time.

Potentially relevant existing code areas include billing
services/repositories, tenant API routes, schema and Super Master
integrations/secrets screens. Inspect exact current files before writing
the implementation prompt.

Risks:

-   Incorrect tenant-to-gateway key mapping.
-   Exposing secret keys to the browser.
-   Accepting unverified webhook events.
-   Duplicate webhook processing.
-   Marking an invoice paid before verified payment confirmation.
-   Mixing payment records across hostel databases.

Do not activate live Razorpay mode or make real charges without explicit
user approval.

### Stage 18 --- Email notifications with Resend

Objective:

-   Configure and test transactional email delivery.
-   Keep API keys in Worker secrets.
-   Define sender/domain verification, templates, retries and audit
    behavior.
-   Test with controlled recipient addresses before enabling real
    student notifications.

### Stage 19 --- WhatsApp Business Cloud API

Objective:

-   Implement official Meta WhatsApp Business Cloud API integration.
-   Keep tokens server-side.
-   Verify webhook signatures and event authenticity.
-   Respect message templates, opt-in and delivery status.
-   Test using approved test configuration before enabling hostel-wide
    notifications.

------------------------------------------------------------------------

## 8. How we work with Antigravity

Follow this workflow for every meaningful feature or bug:

1.  **Understand requirement** --- clarify the expected user-visible
    behavior and acceptance criteria.
2.  **Inspect only relevant existing code** --- avoid broad repository
    audits unless the problem genuinely requires them.
3.  **Prepare one complete implementation prompt** --- include exact
    scope, constraints, files to inspect, behavior, tests and
    exclusions.
4.  **Implement** --- Antigravity makes the targeted changes.
5.  **Review output** --- inspect root cause, files changed, API
    changes, database impact and security implications.
6.  **Verify** --- run the required checks and inspect actual results.
7.  **Test locally** --- test the real user workflow in the browser.
8.  **Document** --- update the relevant milestone report and this
    handover document.

### Antigravity prompt requirements

Every prompt should state:

-   Work only in Project A.
-   Stay on existing `main`; do not create a branch.
-   Do not modify Project B.
-   Do not expose or print secrets.
-   Do not modify production data or run migrations without explicit
    approval.
-   Preserve the existing architecture and business rules.
-   Avoid unrelated refactors.
-   Run the required verification commands.
-   Do not deploy automatically unless explicitly requested.
-   Provide a final report listing files changed, behavior changed,
    tests and actual results, database impact and remaining risks.

Use Antigravity where it adds value, but conserve usage by making one
well-scoped inspection/implementation request rather than repeated broad
prompts.

------------------------------------------------------------------------

## 9. Local development and testing instructions

### 9.1 Open the correct project

``` bash
cd /Users/sohal/Downloads/testing-project/hostel-management
pwd
git status --short --branch
```

Confirm the path is Project A before running commands.

### 9.2 Start local development

The established combined command is:

``` bash
npm run dev:all
```

Relevant local URLs:

-   Frontend: `http://localhost:5173`
-   Local Worker: `http://127.0.0.1:8787`
-   Local Admin:
    `http://localhost:5173/hostel/sohail-student-residency/admin`
-   Local Student:
    `http://localhost:5173/hostel/sohail-student-residency/student`
-   Local Super Master entry: `http://localhost:5173/super-master` or
    the root/control-plane route according to the current router
    configuration.

The Vite development server proxies `/api` and `/health` to the local
Worker on port 8787.

If `npm run dev:all` fails, inspect its output before starting duplicate
processes. The separate scripts are:

``` bash
npm run dev
npm run dev:api
```

Use separate terminals only if needed.

### 9.3 Local secrets

-   Worker local secrets are kept in `worker/.dev.vars`.
-   This file is gitignored.
-   Never paste its contents into ChatGPT, Antigravity prompts,
    screenshots or logs.
-   Do not overwrite existing local values casually.

### 9.4 Verification commands

Run the relevant checks after code changes:

``` bash
npm run typecheck
npm run worker:typecheck
npm run build
npm run worker:test
```

A passing build/test suite is necessary but not sufficient. Perform
browser testing for the changed workflow.

### 9.5 Browser testing after routing changes

Custom-domain staging:

-   `https://master.s2prime.com/super-master`
-   `https://hostel-demo.s2prime.com/admin`
-   `https://hostel-demo.s2prime.com/student`

Check:

1.  Correct portal is selected for each hostname.
2.  No Super Master login is shown on a hostel domain.
3.  Admin login works.
4.  Admin workspace loads real hostel data.
5.  Student login and portal work.
6.  No `DEV_ROUTING_DISABLED` errors occur on custom domains.
7.  Local slug routes still work on localhost.
8.  Unknown/unverified hostnames fail closed.

### 9.6 Test accounts

Use the existing authorized Super Master, Hostel Admin and Student test
accounts configured in the project/staging environment. Do not put
passwords, reset tokens or secrets in this document. If credentials are
unavailable, use the application's established secure reset/bootstrap
process rather than inventing or reusing credentials.

------------------------------------------------------------------------

## 10. New ChatGPT session instructions

> **ChatGPT Mentor: Read this entire handover document and continue
> directly from the last completed milestone.**
>
> Treat all documented completed work and decisions as established
> project history.
>
> Do not repeat completed investigations, audits or implementations.
>
> Do not ask me to repeat information already documented.
>
> Only inspect files when necessary for the next actual development
> task, or when a reported issue requires verification.
>
> First tell me our current status and the exact next development task.
> Then continue helping me build the project.

Additional operating instructions:

-   Be a practical technical mentor. Explain in clear, simple English
    with step-by-step actions.
-   Use the current project context; do not invent results or claim
    unverified work is complete.
-   Respect the user's preference for the existing `main` branch; do not
    suggest creating another branch.
-   Keep the user in control of deployment and production changes.
-   Do not ask for credentials or secrets.
-   Do not repeat investigations that have already established a root
    cause.
-   When starting the next session, state that Stage 16 custom-domain
    routing has been fixed and browser-verified, and that the next task
    is the user's chosen design refinement target, followed by Razorpay
    test-mode integration.

------------------------------------------------------------------------

## 11. Latest session summary

**Date:** 12 December 2026

Completed today:

1.  Resolved the host-aware root entry issue so Super Master and Hostel
    Admin login pages are selected based on the verified hostname.
2.  Fixed the custom-domain Admin/Student API routing bug that
    incorrectly selected development-only tenant API paths.
3.  Automated checks reported passing: frontend typecheck, Worker
    typecheck, production build and 148/148 Worker tests.
4.  User confirmed DNS was resolved and Cloudflare staging deployment
    was working.
5.  Browser evidence showed the Super Master portal and connected
    Platform Control DB.
6.  Browser evidence showed the Admin Financial Overview page loading on
    `hostel-demo.s2prime.com/admin` with displayed tenant billing
    metrics.

Not confirmed today:

-   R2 binding and object operations.
-   Student portal end-to-end browser test after the latest fix.
-   All Admin features and all APIs.
-   Exact latest deployed commit SHA.
-   Razorpay, Resend and WhatsApp end-to-end integration.

**Next session starting point:** Do not re-investigate the resolved
custom-domain API routing bug unless it reappears. Ask which screen the
user wants to design/refine first. Then plan Razorpay test-mode
integration after the design task or in the order the user chooses.
