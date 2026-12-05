# HOSTEL MANAGEMENT SaaS — DEVELOPMENT CONTINUATION NOTES

**Last updated:** 5 December 2026  
**Project:** Hostel Management SaaS  
**Current focus:** Hostel Admin Portal — Accommodations, Admissions & Bed Allocation  
**Development environment:** Localhost  
**Status:** Accommodations & Pricing redesign implemented and visually tested

---

# 1. Project Information

**Project directory:**

`/Users/sohal/Downloads/testing-project/hostel-management`

**Technology stack:**
- Frontend: React, Vite, TypeScript
- Backend: Cloudflare Workers
- Database: Neon PostgreSQL
- ORM: Drizzle ORM
- Storage: Cloudflare R2
- Development tool: Google Antigravity
- Local development: `npm run dev:all`

**Important development rules:**
1. Preserve the existing architecture.
2. Do not deploy to production until local development is sufficiently complete.
3. Do not delete existing student records, invoices, allocations, or historical data.
4. Inspect existing implementation before modifying code.
5. Prefer cohesive milestones instead of multiple small prompts.
6. Use code-change-only prompts when appropriate to conserve Antigravity quota.
7. Run local tests ourselves after Antigravity finishes coding.
8. Do not generate Antigravity prompts until the architecture discussion and requirements are settled.

---

# 2. SaaS Architecture

The application has three primary roles:

1. Super Master
2. Hostel Admin
3. Hostel Student

### Database architecture

**Platform Control Database — Neon**
- Hostel registry
- Hostel domains
- Tenant database references
- Subscription plans
- Subscription assignments
- Subscription payments
- Integration metadata
- Platform audit logs

**Independent Neon database for each hostel**
- Hostel Admin authentication
- Student authentication
- Buildings
- Floors
- Rooms
- Beds
- Fee plans
- Student admissions
- Bed reservations
- Allocations
- Invoices
- Payments
- Attendance
- Complaints
- Other hostel operational data

Every hostel must remain isolated from other hostels.

### Hostel A

- Slug: `sohail-student-residency`
- Display name: `Sohail Student Residency`
- Local route: `/hostel/sohail-student-residency/admin`

---

# 3. Subscription Management — Completed

Super Master controls subscription plans and entitlements.

Initial plans:

| Plan | Buildings | Active student accounts |
|---|---:|---:|
| Basic | 1 | 30 |
| Advanced | 2 | 60 |

Important decisions:

- Both plans are paid.
- Super Master creates and manages plans.
- Hostel Admin cannot independently activate or approve an upgrade.
- Super Master approves subscription requests and confirms payments.
- Plan capacity is configurable.
- Existing subscribers retain their plan version until an explicit migration or renewal.
- Subscription payments are separate from student fee payments.
- Grace period protects existing students and their data.
- Backend enforces subscription limits.

### Subscription Management redesign

Completed:
- Overview
- Plans
- Hostel Subscriptions
- Upgrade Requests
- Subscription Payments
- Expiring & Grace
- History & Audit
- Dynamic Plan Builder

Razorpay configuration remains in:

`Super Master → Hostel Registry → Hostel → Edit → F. Integrations`

Do not add duplicate payment gateway credentials to Subscription Management.

---

# 4. Student Admission Through QR — Implemented

Hostel Admin can generate:

1. Permanent Registration QR
2. Campaign-based QR codes

Permanent QR:
- Available continuously while active.
- Can be paused or revoked.
- Does not automatically expire.

Campaign QR:
- Multiple campaigns.
- Configurable expiry.
- Can be paused or revoked.
- Tracks application source.

### Public registration workflow

Student scans QR and opens a browser-based registration form.

The form contains:
- Personal details
- Contact details
- Typed identity information
- Student photograph

**Important:** The public registration form now requires only the student photograph for file upload.

Identity document and supporting document file uploads were removed.

Typed identity information remains where applicable.

### Application review

Admin can:
- Inspect applications.
- Mark Under Review.
- Approve.
- Request Correction.
- Reject.

Correction workflow:
- Admin selects fields requiring correction.
- Student receives a secure correction link.
- Student updates only requested fields.
- Application returns to review.
- Previous application versions and audit history are preserved.

Student cannot log in merely by submitting the application.

---

# 5. Admission, Allocation and Invoice Workflow

The agreed workflow:

1. Student submits QR application.
2. Admin reviews application.
3. Admin approves admission.
4. Student moves to Approved / Awaiting Bed.
5. Admin selects accommodation.
6. Admin selects fee plan.
7. Admin selects billing cycle.
8. Admin sets residency start date.
9. System calculates applicable charges and pro-rata.
10. Admin confirms admission and bed allocation.
11. First invoice is generated.
12. Student becomes an active resident.

Admission approval and accommodation allocation are separate concepts.

The student account invitation is also separate from bed allocation.

### Bed allocation must enforce

- Correct building
- Correct floor
- Correct room
- Available bed
- Gender restrictions
- Single-gender or co-living policies
- Room capacity
- Subscription capacity
- Reservation conflicts
- Double-booking prevention

### Invoice rules

The first invoice is generated when the Admin confirms bed allocation.

Invoice creation must be idempotent so repeated confirmation cannot create duplicate invoices.

---

# 6. Accommodation Management — Latest Completed Work

Previous problems:

- Admin could create a building but rooms were being created under an unassigned/default building.
- Room creation used free-text floor labels.
- Room creation and bed creation were disconnected.
- Subscription building limits were not properly reflected in the UI.
- Three permanent forms made the page cluttered.

### Latest redesign

Antigravity redesigned:

`Hostel Admin Portal → Accommodations & Pricing → Buildings, Rooms & Beds`

The page now includes:

**Subscription summary cards**
- Current Plan
- Building Usage
- Buildings
- Rooms
- Beds
- Occupancy

**Building management**
- Building Name
- Building Code
- Total Floors
- Location / Address Notes
- Description
- Active status

**Room management**
- Mandatory Building selection
- Dependent Floor selection
- Room Number
- Room Type
- Occupancy Policy
- Gender Restriction
- Room Capacity
- Number of Beds to Create

**Bed management**
- Building
- Floor
- Room
- Bed Code
- Notes

### Backend enforcement

Implemented:
- Building entitlement validation.
- Building limit enforcement.
- Duplicate building code validation.
- Mandatory active building for new rooms.
- Floor validation against the selected building.
- Duplicate room number validation within a building.
- Initial bed creation together with room creation.
- Bed code uniqueness within a room.
- Room update validation.
- Compensating rollback when room and initial bed creation fails.
- Preservation of existing allocations, reservations and history.

### Hierarchical inventory

The page now presents:

`Building → Floors → Rooms → Beds`

It includes expandable inventory, occupancy summaries, and quick Add Room, Add Bed and Edit actions.

The Fee Plans & Pricing Rules tab remains intact.

### Legacy unassigned rooms

Existing records with `buildingId = null` are detected.

The UI displays an Unassigned Rooms Detected section with an Assign Building action.

The Admin can manually assign legacy rooms to an active building and floor.

No existing room or bed should be automatically moved based on its name.

---

# 7. Latest Local Testing Results — 5 December 2026

### Worker build issue

The first attempt to run:

`npm run dev:all`

failed with:

`Expected ";" but found ","`

Location:

`worker/src/modules/billing/billing.repository.ts:663`

A targeted syntax fix was needed.

The subsequent local screenshot shows the application running again, with the Hostel Admin Portal accessible.

Do not assume every automated test has passed merely because the UI loads.

### Current screenshot observations

The Accommodations & Pricing page displays:

- Current Plan: Basic
- Building Usage: 1 / 1
- Buildings: 1
- Rooms: 5
- Beds: 8
- Occupancy: 0%

The page also shows:

- KTK-building
- Five floors
- Three rooms
- Six beds
- Two unassigned legacy rooms

The two legacy rooms are:
- Room 101
- Room 201

The Admin has an Assign Building action for both.

A success notification also confirms:

`Created room "203" in KTK-building (Floor 2) with 1 bed(s).`

### What this confirms

The new UI is visibly working.

The Basic plan building limit is reflected correctly: one building is allowed and the Add Building action is disabled when the limit is reached.

Room creation is now associated with an explicitly selected building and floor.

Initial bed creation is integrated into room creation.

**Still required:** Complete automated verification and test all create/edit/allocation scenarios before considering this milestone fully verified.

---

# 8. Current Next Steps

## Priority 1 — Complete Accommodations & Pricing testing

Test:

1. Basic plan allows exactly one building.
2. Add Building is disabled after reaching the limit.
3. Upgrade Plan navigation works.
4. Add Room requires building selection.
5. Floor options match the selected building.
6. Creating a room with three beds creates exactly three beds.
7. Beds appear under the correct room.
8. Editing a room preserves its existing beds and allocation history.
9. Assigning Room 101 and Room 201 to KTK-building works safely.
10. Inactive buildings cannot receive new rooms.
11. Refresh displays updated inventory.
12. Fee Plans & Pricing Rules remain functional.

## Priority 2 — Verify Admission Allocation

Navigate to:

`Hostel Admin Portal → Admissions & QR → Applications Queue`

Test:

1. Select a pending application.
2. Select KTK-building.
3. Select the correct floor.
4. Select an eligible room.
5. Select an available bed.
6. Select a fee plan.
7. Select billing cycle.
8. Set residency start date.
9. Review the calculated invoice.
10. Confirm Admission & Allocate Bed.

Verify:
- Building/floor/room/bed relationships.
- Student allocation.
- First invoice creation.
- No duplicate invoice on repeated requests.
- Student status transitions.
- Correct tenant database persistence.

## Priority 3 — Student Account Invitation

Verify:
- Admin can trigger an invitation after admission approval.
- Student receives a secure invitation when email integration is active.
- Invitation is single-use and time-limited.
- Student sets their own password.
- Account activation is separate from active residency.
- A student awaiting a bed cannot be treated as an allocated resident.

## Priority 4 — Automated verification

Run these when the relevant coding changes are complete:

`npm run worker:typecheck`

`npm run worker:test`

`npm run typecheck`

`npm run build`

`npm --prefix worker run drizzle:check:control`

`npm --prefix worker run drizzle:check:hostel`

Use the existing local development command:

`npm run dev:all`

Do not deploy to production during these tests.

---

# 9. Production Readiness — Future Work

Before production deployment, review:

- Cloudflare Worker production configuration.
- Production secrets and environment variables.
- R2 upload and access policies.
- Neon connection management.
- Tenant isolation.
- Authentication and session security.
- Domain-to-hostel routing.
- Email delivery through Resend.
- WhatsApp integration.
- Razorpay student fee payment verification.
- Backup and recovery.
- Rate limiting.
- Audit logging.
- Error monitoring.
- Production migrations.
- Mobile responsiveness.

The application is still in local development. Do not claim production readiness yet.

---

# 10. Important Development Instructions for the Next Session

Start by reading these continuation notes.

Current focus:

**Hostel Admin Portal → Accommodations & Pricing**

The latest redesign is implemented and the local page is visibly working.

Do not redesign the page again unless a real issue is identified.

Continue with testing and verification first.

Do not ask me to repeat the previous architecture decisions.

Do not generate an Antigravity prompt immediately. First discuss the next issue, understand the expected behavior, and agree on the implementation.

When a coding prompt is requested:
- Make it a focused, cohesive milestone.
- Ask Antigravity to inspect existing code before editing.
- Preserve existing architecture and database records.
- Avoid unnecessary test/build commands inside the prompt when we intend to run local tests ourselves.
- Require an honest final report distinguishing code changes from verified results.

**Next starting point: Complete local testing of the redesigned Accommodations & Pricing page, then verify the full admission-to-bed-allocation-to-invoice workflow.**
