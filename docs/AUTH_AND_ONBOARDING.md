# Authentication & School Onboarding

## Principles

- **No public self-signup.** Individual students and teachers cannot create accounts on their own.
- Schools request access from the product owner (you). Access is granted only after approval and payment.
- **Login** for teachers and students uses **email + password**.
- **Username** is separate: used for internal linking, data tracking, leaderboards, and UI display — not for authentication.
- Subscription / subject access lives on the **student account** as consumable access tickets (see [Subscriptions](#subscriptions--access-tickets)).

---

## High-level flow

```text
School contacts you
        ↓
You approve or deny request (seat counts + subscription intent)
        ↓ (if approved)
School receives email link → school allocation portal (semi-guest account)
        ↓
School allocates classes, seats, names, subscription tiers → submits
        ↓
You approve or deny allocation
        ↓ (if approved)
System calculates cost → Stripe invoice emailed to school
        ↓
School pays invoice
        ↓
Teacher bootstrap accounts issued (email/username + one-time password)
        ↓
Teachers first login → set permanent password + choose username
        ↓
Teachers create classes → enter each student’s name + email
        ↓
Students receive invite email (email fixed + one-time password)
        ↓
Students first login → set permanent password + choose username
```

---

## Phase 1 — School request (manual intake)

Schools contact you (email/form outside the app initially) with at least:

| Field | Purpose |
|---|---|
| School name / identity | Who is requesting |
| Contact email | Where links, invoices, and credentials are sent |
| Requested teacher account count | Seat budget |
| Requested student account count | Seat budget |
| Desired subscription / subject access | Rough intent (tiers refined in Phase 2) |

**Your action:** approve or deny.

- **Denied:** school is notified; no portal access.
- **Approved:** create a **school request** record and invite the contact into the allocation portal.

---

## Phase 2 — School allocation portal (semi-guest)

After Phase 1 approval, the contact email receives a link to a **school allocation portal**.

### Account type

- A Firebase Auth user tied to the supplied school contact email.
- Role: `school_contact` (or equivalent custom claim).
- “Semi-guest”: can only manage **their pending school allocation** — not the full product, not student data, not billing admin tools.

### What the school configures

- How many **classes** they want (within approved seat budgets)
- Approximate / planned **students per class**
- **Class labels** (e.g. class names)
- **Subscription / subject access** per class and/or per student seat (paid tiers for subject access — to be priced later)
- Any other labelling needed for invoicing (campus, year level, etc.)

When happy, the school **submits** the allocation package for your review.

---

## Phase 3 — Allocation approval & invoicing

**Your action:** approve or deny the submitted allocation.

### If denied

- School is notified and can revise/resubmit (policy TBD).

### If approved — calculate cost & invoice

1. System totals cost from:
   - Number of teacher seats
   - Number of student seats
   - Selected subscription tiers / subject access packages
   - Subscription period (e.g. term / year — TBD)
2. An **invoice** is sent to the school contact email.

### Stripe (recommended)

You already have a Stripe account — use it for B2B school billing:

| Approach | Fit |
|---|---|
| **Stripe Invoicing** | Best match: you approve → create invoice for the school customer → Stripe emails the invoice → school pays |
| **Stripe Billing + invoices** | Useful if schools become recurring subscribers with products/prices in Stripe |
| **Firebase + Stripe extensions** | Optional helpers: [Run Payments with Stripe](https://extensions.dev/extensions/invertase/firestore-stripe-payments), [Send Invoices using Stripe](https://firebase.google.com/products/extensions/firestore-stripe-invoices); or custom Cloud Functions calling the Stripe API |

**Recommended pattern for this product:**

1. On allocation approval, a Cloud Function creates/updates a Stripe **Customer** for the school and creates a Stripe **Invoice** (line items from seats + tiers).
2. Stripe sends the invoice to the school email.
3. On `invoice.paid` webhook → Cloud Function **provisions** teacher bootstrap accounts and marks the school as `active`.

Do **not** provision live teacher/student logins until payment is confirmed (unless you explicitly allow a grace period later).

---

## Phase 4 — Teacher bootstrap & first login

After payment:

1. System creates one Firebase Auth user per paid **teacher seat**.
2. Credentials are delivered securely (email preferred):
   - Login email (school-supplied or generated — TBD)
   - **One-time password (OTP)**
   - Optional temporary display username for tracking until they choose their own
3. Teacher signs in with **email + OTP**.
4. App forces an onboarding step:
   - Set a **new permanent password**
   - Choose a **username** (display / internal identity)
5. Role custom claim: `teacher`.
6. Teacher account is linked to the school and to the seat allocation they were paid for.

---

## Phase 5 — Class creation & student invites

Teachers create classes that consume/link to their school’s paid allocations (see [CLASS_MANAGEMENT.md](./CLASS_MANAGEMENT.md)).

For each class, the teacher enters every student:

| Field | Required |
|---|---|
| First name | Yes |
| Last name | Yes |
| Email | Yes |

On submit:

1. System creates (or links) the student Auth user with that **email** already set.
2. Student receives an email with:
   - Login email (already their address)
   - **One-time password**
   - Link to the app
3. Student signs in with email + OTP, then must:
   - Set a permanent password
   - Choose a username
4. Student is enrolled in the class (or given a class code path — see class docs).

---

## Login rules (teachers & students)

| Concept | Rule |
|---|---|
| Authentication | Email + password only |
| Username | Not used to log in; used for display, leaderboards, internal linking, analytics |
| First login | Must change OTP → permanent password; must set username if not set |
| Password reset | Standard email reset flow after account is activated |

---

## Subscriptions & access tickets

### Where access lives

- Subscription / subject access status is attached to the **student account** (not only to a class).
- Paid entitlements are represented as **access tickets** (tokens) for subject/tier combinations.

### Consuming a ticket

When a student is invited to (or joins) a class that requires a subject covered by their subscription:

1. System checks the student has an **unused** ticket matching that subject/tier (or a compatible package).
2. If yes → ticket is **consumed** (bound to that class/enrolment).
3. If no → enrolment is blocked (or queued) until the school purchases more access.

### Multi-class / multi-subject students

- A student may hold multiple tickets (e.g. Maths + English).
- Joining Class A (Maths) consumes a Maths ticket.
- Joining Class B (English) consumes an English ticket.
- Rejoining or moving classes: ticket transfer/refund rules TBD (document when decided).

Teachers and school allocations define how many tickets of each type were purchased; students receive tickets according to the approved allocation / invite process.

---

## Roles summary

| Role | How created | Can do |
|---|---|---|
| `platform_owner` | You (manual / admin) | Approve requests, approve allocations, oversee billing provisioning |
| `school_contact` | After Phase 1 approval | Fill allocation portal; view school billing status |
| `teacher` | After invoice paid + bootstrap | Create classes, invite students, log content, view class metrics |
| `student` | Teacher invite after class setup | Complete revision sessions; use entitled subjects |

---

## Security notes

- Client apps must **not** create arbitrary Auth users. Provisioning uses **Firebase Admin SDK** in Cloud Functions (or an admin backend).
- Roles should be stored as **Firebase Auth custom claims** (`role`, `schoolId`, etc.) and enforced in Firestore Security Rules.
- One-time passwords should be high-entropy, single-use in product logic (force password change + flag `mustResetPassword`).
- School allocation portal access should expire or lock after final activation (policy TBD).

---

## Open items

- Exact intake channel for school requests (form vs email)
- Subscription period lengths and tier catalogue / pricing
- Whether teacher login emails are school-provided or generated
- Ticket transfer rules when students change classes
- Invoice currency, tax, and school purchase-order support
- Whether Phase 1 can be partially self-serve later

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-21 | Initial school request → allocation → Stripe invoice → teacher/student OTP onboarding and access-ticket model documented. |
