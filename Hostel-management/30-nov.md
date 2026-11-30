# HOSTEL MANAGEMENT SaaS
## Primary Architecture & Project Foundation

**Document:** Architecture Planning — Version 1.0  
**Date:** 30 November 2026  
**Status:** Architecture decisions agreed; implementation not started.

---

## 1. Project Overview

We are building a commercial, multi-tenant Hostel Management SaaS platform.

The platform will support multiple independent hostels. Each hostel will have:

- Its own custom domain.
- Its own Neon PostgreSQL project.
- Its own database connection URL.
- Its own Hostel Admin.
- Its own students and operational records.
- Its own branding.
- Its own Razorpay and Resend configurations.

All hostels will use one centralized application and shared Cloudflare R2 file storage.

**Core architectural principle:**

One application + independent hostel databases + independent domains + centralized file storage + centralized platform control.

---

## 2. Three User Roles

### 2.1 Super Master

Exclusive platform-owner access.

Responsibilities:

- Create and manage hostels.
- Activate, suspend and deactivate hostels.
- Configure each hostel's database.
- Configure Razorpay and Resend.
- Configure custom domains.
- Create Hostel Admin accounts.
- Configure Google OAuth.
- Configure WhatsApp integration.
- Monitor platform subscriptions.
- Monitor storage usage.
- Monitor platform analytics.
- Access audit logs.
- Manage global platform settings.

### 2.2 Hostel Admin

Each hostel receives its own administrator account.

Responsibilities:

- Manage hostel profile.
- Manage rooms and beds.
- Create student accounts.
- Manage student admissions.
- Allocate and transfer rooms.
- Manage student fees.
- Track payments.
- Manage attendance.
- Manage complaints.
- Manage notices and announcements.
- Manage hostel staff.
- Generate reports.
- Manage hostel operations.

Hostel Admin cannot access Super Master or another hostel's data.

### 2.3 Hostel Students

Every student receives an individual account created by the Hostel Admin.

Responsibilities:

- View personal profile.
- View room and bed details.
- View fee information.
- Pay hostel fees.
- View payment history.
- Download receipts.
- View attendance.
- Submit complaints.
- View announcements.
- View food menus.
- Submit leave requests.
- Receive notifications.

Students can access only their own authorized information.

---

## 3. Database Architecture — MOST IMPORTANT

### Independent Neon Projects (Option B)

Every hostel gets a completely separate Neon project.

Example:

| Tenant | Database infrastructure |
|---|---|
| Hostel A | Independent Neon Project A |
| Hostel B | Independent Neon Project B |
| Hostel C | Independent Neon Project C |
| Hostel D | Independent Neon Project D |

Each project has its own:

- PostgreSQL database.
- Connection URL.
- Project resources.
- Compute configuration.
- Storage allocation.
- Database credentials.

No shared operational database between hostels.

### Platform Control Database

Super Master will have a separate Neon PostgreSQL project.

Its purpose is to store:

- Hostel registry.
- Hostel IDs.
- Custom domain mappings.
- Database connection secret references.
- Integration configuration references.
- Subscription records.
- Hostel activation status.
- Platform audit logs.

It will NOT contain the operational student records of individual hostels.

### Database routing

The centralized application must identify the hostel and securely connect to its corresponding Neon project.

Example:

`www.hostela.com` → Hostel A → Neon Project A

`www.hostelb.in` → Hostel B → Neon Project B

`www.hostelc.com` → Hostel C → Neon Project C

Database connections must be securely managed and pooled. One tenant's database credentials must never be exposed to another tenant.

---

## 4. Centralized Cloudflare R2 Storage

All hostels share one Cloudflare R2 storage bucket.

**Initial planned storage capacity: 10 GB shared.**

Storage responsibilities:

- Hostel logos.
- Student profile photos.
- Student documents.
- Admission documents.
- Payment receipts.
- Other uploaded files.

### Proposed object-key structure

```text
hostel-management/
│
├── hostel-a/
│   ├── logo/
│   ├── students/
│   ├── documents/
│   └── receipts/
│
├── hostel-b/
│   ├── logo/
│   ├── students/
│   ├── documents/
│   └── receipts/
│
└── hostel-c/
    ├── logo/
    ├── students/
    ├── documents/
    └── receipts/
```

Important:

- This is logical object-key organization.
- Backend authorization must enforce tenant ownership.
- Private documents must not be publicly accessible.
- Track storage consumption per hostel.
- Implement file-size restrictions and image compression.
- Implement storage alerts and usage monitoring.

---

## 5. Domain Architecture

Every hostel uses its own domain.

Examples:

- www.hostela.com
- www.hostelb.in
- www.hostelc.com

No hostel subdomains.

### Domain routing

One centralized Cloudflare Workers application serves all domains.

Expected flow:

1. Hostel domain points to the platform.
2. Cloudflare receives the request.
3. Application identifies the hostname.
4. Platform Control Database resolves the domain.
5. Application identifies the correct hostel.
6. Correct tenant configuration is loaded.
7. Correct branding and database are selected.
8. Hostel-specific website is displayed.

Required functionality:

- Custom domain registration.
- Domain verification.
- DNS configuration.
- HTTPS and SSL.
- Domain-to-hostel mapping.
- Domain activation and suspension.
- Protection against hostname spoofing.

---

## 6. Super Master — Hostel Configuration

Inside Super Master, create a dedicated Hostel Management section.

Each hostel has its own configuration.

### Hostel-specific configuration fields

1. Hostel Name.
2. Hostel ID (system generated).
3. Hostel Logo.
4. Hostel Branding.
5. Neon PostgreSQL Connection URL.
6. Razorpay Key ID.
7. Razorpay Secret.
8. Resend Configuration.
9. Custom Domain.
10. Hostel Admin ID.
11. Hostel Admin Initial Password.
12. Hostel Activation Status.

Super Master can create, update, test and manage these configurations.

Credentials must be stored securely, not as readable database fields.

Admin passwords must be hashed. Prefer temporary credentials or an account activation flow.

---

## 7. Global Integrations

Google OAuth and WhatsApp are controlled exclusively by Super Master.

### Google OAuth

- One centrally managed Google OAuth integration.
- Super Master configures credentials.
- Shared authentication infrastructure.
- Correct callback and account authorization handling.

### WhatsApp

- Centrally managed WhatsApp integration.
- Super Master controls API credentials.
- Platform notification service.
- Messages must be routed to the correct hostel.
- Message logs and delivery status.

Whether one WhatsApp Business number or multiple centrally managed numbers will be used remains to be decided.

---

## 8. Other Integrations

### Razorpay

Two payment purposes:

**A. Platform Subscription**

Hostel Admin/hostel owner pays our platform subscription.

**B. Student Fee Collection**

Students pay their respective hostel fees.

Each hostel has its own Razorpay configuration for student fee collection.

Platform subscription payments are managed separately.

### Resend

- Email notifications.
- Student admission notifications.
- Payment confirmations.
- Fee reminders.
- Password/account activation emails.

Each hostel has its own Resend configuration.

---

## 9. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript |
| Build tool | Vite |
| UI | Tailwind CSS + Shadcn UI |
| Backend | Cloudflare Workers |
| Hosting | Cloudflare |
| Control database | Neon PostgreSQL |
| Hostel databases | Separate Neon projects |
| ORM | Drizzle ORM |
| File storage | Cloudflare R2 |
| Authentication | Secure role-based authentication |
| Email | Resend |
| Google integration | Google OAuth |
| Messaging | WhatsApp Business API |
| Payments | Razorpay |
| AI development | Google AI Studio |
| Coding agent | Google Antigravity |
| Additional coding assistant | Claude Code (optional) |

---

## 10. Security Requirements

Security is a foundational requirement.

- Strict separation between all hostel databases.
- Role-based authorization.
- Secure tenant/domain resolution.
- Encrypted database connection strings.
- Managed secret storage.
- Password hashing.
- Secure sessions.
- Protected student documents.
- Tenant-aware file authorization.
- Audit logs for important operations.
- Payment webhook signature verification.
- Rate limiting.
- Backup and recovery planning.
- Secure configuration changes.

Super Master has platform-level authority. Hostel Admin has authority only over their own hostel. Students have access only to their permitted personal records.

---

## 11. Development Roadmap

### Phase 1 — Architecture and Foundation
- Finalize system architecture.
- Define database schemas.
- Design tenant registry.
- Define domain routing.
- Design secure database connection management.

### Phase 2 — Core Infrastructure
- Create Platform Control Database.
- Build Neon project provisioning/configuration workflow.
- Integrate Cloudflare R2.
- Implement tenant resolution.
- Implement custom domain routing.

### Phase 3 — Authentication
- Super Master login.
- Hostel Admin login.
- Student login.
- Role-based authorization.
- Secure account creation.

### Phase 4 — Super Master
- Dashboard.
- Hostel Management.
- Individual database configuration.
- Domain Management.
- Environment and Configuration.
- Integration Management.
- Subscription Management.

### Phase 5 — Hostel Admin
- Dashboard.
- Rooms and beds.
- Student admissions.
- Staff.
- Attendance.
- Fees.
- Complaints.
- Reports.

### Phase 6 — Student Portal
- Student dashboard.
- Personal information.
- Room information.
- Fee payments.
- Receipts.
- Complaints.
- Notifications.

### Phase 7 — Integrations
- Google OAuth.
- WhatsApp.
- Resend.
- Razorpay.

### Phase 8 — Testing and Production
- Security audit.
- Tenant isolation testing.
- Database connection testing.
- Payment testing.
- Domain testing.
- R2 access testing.
- Performance testing.
- Production deployment.

---

## 12. Development Rules

1. Discuss architecture before implementation.
2. Do not change the approved primary architecture without discussion.
3. Use Google Antigravity as the primary coding agent.
4. Use Google AI Studio for Gemini experimentation and AI features.
5. Work in controlled development stages.
6. Every stage requires implementation, testing and verification.
7. Never assume a feature is complete just because code was generated.
8. Keep documentation updated.
9. Do not compromise tenant isolation.
10. Build a production-ready SaaS, not merely a demonstration website.

---

## 13. Current Project Status

**Architecture planning:** Completed for the decisions documented above.

**Development:** Not started.

**Next activity:** Review and finalize the detailed technical blueprint, including database schemas, Neon project provisioning, domain routing, Cloudflare R2 authorization, authentication and secret management.

**Important:** No Antigravity development prompt has been generated or executed yet.

---

# PROJECT VISION

Build a professional, secure, scalable Hostel Management SaaS platform that can support multiple independent hostels through one centralized application while maintaining independent databases, domains, branding and configurations.

**One Platform. Independent Hostels. Centralized Control.**
