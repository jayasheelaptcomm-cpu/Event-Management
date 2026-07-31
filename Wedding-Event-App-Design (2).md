# Wedding/Marriage Event Management App — System Design

## Suggested App Names
| Name | Why it works |
|---|---|
| **VivahLink** | "Vivah" (marriage, Hindi/Sanskrit) + "Link" — connects couple, vendors, and planners |
| **ShaadiTrack** | Simple, familiar, tells users exactly what it does (track your shaadi) |
| **WedFlow** | Modern, implies smooth workflow of tasks/billing/status |
| **EventKarma** | Broader (works for any event, not just weddings), catchy |
| **Vivora** | Invented, brandable, easy to trademark/domain |

**Recommended: WedFlow** — short, works in English and easily paired with taglines like "Plan. Track. Pay." It's also easy to extend later if you add other event types (birthdays, corporate events) beyond weddings.

---

## 1. Core Idea
A platform connecting three types of users:
1. **Client (Couple/Family)** — books the event, tracks work progress, pays bills.
2. **Vendor/Staff (Decorator, Caterer, Photographer, etc.)** — updates work status, uploads proof of work, raises bills.
3. **Admin (Event Manager/Owner)** — oversees all events, assigns vendors, approves bills, manages payments.

---

## 2. Core Features

### For Clients
- Create/view event (wedding date, venue, guest count, package selected)
- Real-time **work status timeline** (e.g., Décor: In Progress, Catering: Confirmed, Photography: Pending)
- **Billing dashboard**: itemized bills, advance paid, due amount, payment history
- Pay bills online (UPI/Card/Netbanking) + download invoice/receipt
- Chat/notify vendor or admin
- Guest list & seating management (optional add-on)
- Document storage (contracts, vendor agreements)

### For Vendors/Staff
- View assigned tasks per event
- Update work status (Not Started → In Progress → Completed) with photo/note proof
- Raise/update bills for their service
- View payment status of their raised bills

### For Admin
- Create events, assign vendors/staff
- Approve/edit vendor-raised bills before sending to client
- Master billing dashboard (total cost, received, pending, profit margin)
- Push notifications/announcements
- Reports & analytics (revenue, vendor performance, event calendar)

### Shared
- Authentication (role-based: Client / Vendor / Admin)
- Notifications (push/SMS/email) for status change or payment due
- Multi-event support (client can have only one, admin manages many)

---

## 3. Frontend Design

### Recommended Stack
- **Mobile app:** Flutter (single codebase for Android + iOS) or React Native
- **Admin web panel:** React.js + Tailwind CSS
- **State management:** Riverpod/Provider (Flutter) or Redux Toolkit (React)

### Screen Flow — Client App
```
Login/Signup (OTP based)
   │
   ├── Home Dashboard
   │      ├── Event Summary Card (date, venue, countdown)
   │      ├── Work Status Timeline (progress bar per service)
   │      └── Quick Pay Button
   │
   ├── Billing Section
   │      ├── Itemized Bill List (service, amount, status)
   │      ├── Payment History
   │      └── Pay Now (Payment Gateway)
   │
   ├── Work Status Detail
   │      ├── Per-vendor status card
   │      └── Photo/update feed from vendor
   │
   ├── Documents (contracts, invoices — download PDF)
   │
   ├── Chat/Notifications
   │
   └── Profile/Settings
```

### Screen Flow — Vendor App
```
Login → Assigned Events List → Event Detail
   ├── Task Checklist (update status + upload photo)
   ├── Raise Bill (item, quantity, amount)
   └── Payment Status of raised bills
```

### Screen Flow — Admin Web Panel
```
Login → Dashboard (all events, revenue, pending payments)
   ├── Event Management (create/edit/assign vendors)
   ├── Vendor Management (add/remove, performance)
   ├── Billing & Approvals (approve vendor bills → push to client)
   ├── Payments Ledger
   └── Reports/Analytics
```

### UI Notes
- Use a **progress-timeline component** (like a vertical stepper) for work status — clients love visually seeing "what stage" their wedding prep is at.
- Billing screens should clearly separate **Estimated / Approved / Paid / Due** amounts with color coding (grey/blue/green/red).

---

## 4. Backend Design

### Recommended Stack
- **Language/Framework:** Node.js + Express (or NestJS for structure) — alternatively Django REST Framework
- **Database:** PostgreSQL (relational data: events, bills, payments need strong consistency) + Redis (caching/session)
- **File storage:** AWS S3 / Firebase Storage (for photos, contracts, invoices)
- **Auth:** JWT + OTP-based login (Firebase Auth or custom)
- **Payments:** Razorpay/Stripe integration for online bill payment
- **Notifications:** Firebase Cloud Messaging (push) + Twilio/MSG91 (SMS)
- **Hosting:** AWS/GCP with CI/CD (Docker + GitHub Actions)

### High-Level Architecture
```
[Client App] [Vendor App] [Admin Web]
        │           │            │
        └────────┬──┴────────────┘
                  │  REST/GraphQL API (HTTPS)
                  ▼
          ┌───────────────┐
          │  API Gateway  │
          └───────┬───────┘
                  ▼
   ┌─────────────────────────────┐
   │   Application Server (Node) │
   │  Auth | Events | Billing |  │
   │  Work Status | Notify Svc   │
   └───────────┬─────────────────┘
               ▼
   ┌────────────────────┐     ┌────────────────┐
   │ PostgreSQL (main DB)│    │ S3 (files/media)│
   └────────────────────┘     └────────────────┘
               │
               ▼
      Payment Gateway (Razorpay/Stripe)
```

### Core Database Schema (simplified)

**users**
`id, name, phone, email, role (client/vendor/admin), password_hash, created_at`

**events**
`id, client_id, event_name, event_date, venue, package_type, status, created_at`

**event_services**
`id, event_id, vendor_id, service_type (decor/catering/photo/etc), status (pending/in_progress/completed), notes, updated_at`

**work_updates**
`id, event_service_id, description, photo_url, updated_by, created_at`

**bills**
`id, event_id, service_id, raised_by (vendor_id), item_description, amount, status (draft/approved/sent/paid), approved_by (admin_id), created_at`

**payments**
`id, bill_id, client_id, amount_paid, payment_mode, transaction_id, status, paid_at`

**notifications**
`id, user_id, title, message, is_read, created_at`

### Key API Endpoints (sample)
```
POST   /auth/login
POST   /auth/otp-verify

GET    /events/:id
POST   /events                 (admin creates event)
PUT    /events/:id/assign      (assign vendor to service)

GET    /events/:id/status      (client views timeline)
PUT    /services/:id/status    (vendor updates status)

POST   /bills                  (vendor raises bill)
PUT    /bills/:id/approve      (admin approves)
GET    /bills?event_id=        (client views bills)

POST   /payments/initiate      (create payment order)
POST   /payments/webhook       (gateway confirms payment)

GET    /notifications
```

---

## 5. Suggested Build Phases
1. **Phase 1 (MVP):** Auth, Event creation, Work status timeline, Basic billing (manual entry) — client can view & pay.
2. **Phase 2:** Vendor app with bill-raising + status update workflow, Admin approval flow.
3. **Phase 3:** Payment gateway integration, notifications, invoice PDF generation.
4. **Phase 4:** Analytics dashboard, guest management, chat support.

---

## 6. Notes on Choices
- **PostgreSQL over MongoDB** here because bills/payments need transactional integrity (money-related data should be relational, not document-based).
- **Role-based single app with different views** (rather than 3 separate apps) is simpler to maintain if your team is small — Flutter with route-based role switching works well for this.
- Keep **bill approval as a two-step flow** (vendor raises → admin approves → client sees) so clients never see unverified/inflated bills.
