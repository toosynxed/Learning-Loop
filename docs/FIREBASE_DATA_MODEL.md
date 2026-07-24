# Firebase Architecture & Data Model

This document describes the intended Firebase-backed architecture for Learning Loop: Auth, Firestore data shape, Cloud Functions processes, Stripe invoicing hooks, and high-level security.

It is a **design document** for implementation — not yet deployed configuration.

Official references used for this design:

- [Firebase Auth custom claims](https://firebase.google.com/docs/auth/admin/custom-claims) (roles: teacher/student/admin)
- [Auth triggers with Cloud Functions](https://firebase.google.com/docs/auth/extend-with-functions)
- [Stripe + Firebase payments tutorial](https://firebase.google.com/docs/tutorials/payments-stripe)
- Stripe extensions: [Run Payments with Stripe](https://extensions.dev/extensions/invertase/firestore-stripe-payments), [Send Invoices using Stripe](https://firebase.google.com/products/extensions/firestore-stripe-invoices)
- [Firestore security rules structure](https://firebase.google.com/docs/firestore/security/rules-structure)

---

## Recommended Firebase services

| Service | Role in Learning Loop |
|---|---|
| **Firebase Authentication** | Email/password login for school contacts, teachers, students; custom claims for roles |
| **Cloud Firestore** | Schools, allocations, classes, enrolments, profiles, session metrics, tickets |
| **Cloud Functions** | Approvals side-effects, Stripe invoice create/webhook, user provisioning, OTP invites, class-code join, metric aggregation |
| **Firebase Extensions (optional)** | Stripe payments/invoices helpers |
| **Cloud Secret Manager** | Stripe secret keys, email provider credentials |
| **Firebase Hosting / App Hosting** | Web app delivery (decision TBD) |
| **Trigger Email / SendGrid / etc.** | Invite and OTP delivery emails |

Project must be on the **Blaze (pay-as-you-go)** plan to use Cloud Functions and Stripe network calls.

---

## Identity & roles (Firebase Auth)

### Sign-in provider

- **Email / Password** only for product users (school contact, teacher, student).
- Public self-registration disabled in product UX; accounts created via **Admin SDK** in Cloud Functions after approval/payment/invite.

### Custom claims (examples)

```json
{
  "role": "teacher",
  "schoolId": "sch_abc123",
  "mustResetPassword": true
}
```

| `role` | Meaning |
|---|---|
| `platform_owner` | You — approve requests/allocations |
| `school_contact` | School allocation portal user |
| `teacher` | Class creation, content logging, metrics |
| `student` | Revision sessions |

Claims are set with `admin.auth().setCustomUserClaims(uid, claims)` and enforced in Firestore Security Rules via `request.auth.token.role`.

### Username vs email

- Auth identifier: **email**
- Firestore `users/{uid}.username`: unique display/handle for leaderboards and UI
- Username uniqueness enforced with a `usernames/{normalizedUsername}` mapping document

### One-time password (OTP) bootstrap

1. Cloud Function generates a strong temporary password.
2. `admin.auth().createUser({ email, password, emailVerified: false })`.
3. Set claim `mustResetPassword: true`.
4. Email credentials to user.
5. Client blocks normal app use until password change; then clear claim and force ID token refresh (`getIdToken(true)`).

---

## Process / data flow diagrams

### A. School onboarding → payment → teacher provisioning

```text
[School email contact]
        │
        ▼
(1) schoolRequests/{id}  status: requested
        │  platform_owner approves
        ▼
(2) Create Auth user (school_contact) + email magic/login link
        │
        ▼
(3) schoolAllocations/{id}  drafted by school → status: submitted
        │  platform_owner approves
        ▼
(4) Cloud Function: compute line items → Stripe Customer + Invoice
        │  schoolBilling/{id}  status: invoiced
        ▼
(5) Stripe emails invoice → school pays
        │
        ▼
(6) Stripe webhook invoice.paid
        │
        ▼
(7) Provision teacher Auth users + write teacherSeats + email OTPs
        │  school status: active
        ▼
Teachers first login → password + username
```

### B. Teacher creates class → students invited

```text
Teacher creates classes/{classId}
  - generate classCode (6-char)
  - link schoolId, teacherId, subject/tier
        │
        ▼
Teacher submits roster rows (first, last, email)
        │
        ▼
Cloud Function per student:
  - create/find Auth user
  - attach access tickets from school purchase (as allocated)
  - create enrolments/{id} (or class members subcollection)
  - send OTP email
        │
        ▼
Student first login → password + username → can join sessions
```

### C. Student joins via class code

```text
Student enters classCode
        │
        ▼
Callable Function:
  - resolve class
  - check school + ticket entitlement
  - consume ticket
  - write enrolment
        │
        ▼
Teacher roster / metrics update
```

### D. Session metrics → teacher dashboard

```text
Student completes revision session
        │
        ▼
Write sessionResults/{id} (response times, correctness, recall flags)
        │
        ▼
Function or scheduled job updates
  classes/{id}/metricsAggregate
  enrolments metrics summaries
        │
        ▼
Teacher UI reads aggregates (+ optional per-student summaries)
```

---

## Proposed Firestore collections

Document IDs are examples; prefer Firebase Auto-IDs unless a natural key helps (e.g. usernames, class codes).

### `schoolRequests/{requestId}`

Initial intake before allocation.

```text
schoolName, contactEmail, requestedTeachers, requestedStudents,
desiredTiers[], status: requested|approved|denied,
createdAt, decidedAt, decidedBy
```

### `schools/{schoolId}`

Created when a request is approved (or on payment — prefer on Phase 1 approve as shell, activate on pay).

```text
name, contactEmail, contactUid, status: pending_allocation|pending_payment|active|suspended,
stripeCustomerId, createdAt
```

### `schoolAllocations/{allocationId}`

```text
schoolId, classes[],   // { name, plannedStudents, subjectTiers[] }
teacherSeatCount, studentSeatCount,
status: draft|submitted|approved|denied,
submittedAt, decidedAt
```

### `schoolBilling/{billingId}`

```text
schoolId, allocationId, currency, lineItems[],
amountDue, stripeInvoiceId, status: draft|invoiced|paid|void,
periodStart, periodEnd, paidAt
```

### `users/{uid}`

Profile mirror of Auth user.

```text
role, schoolId, email, username, firstName, lastName,
mustResetPassword, createdAt, activatedAt
```

### `usernames/{normalizedUsername}`

```text
uid
```

Used to reserve unique usernames.

### `teacherSeats/{seatId}` / or `schools/{id}/teacherSeats/{seatId}`

Tracks paid teacher seats and bootstrap state.

```text
schoolId, teacherUid?, bootstrapEmail, status: unassigned|invited|activated
```

### `classes/{classId}`

```text
schoolId, teacherId, name, subjectKeys[],
classCode, classCodeNormalized, status: active|archived,
createdAt, metricsAggregate: {
  avgResponseMs, pctCorrect, pctRecalled, updatedAt, sampleSize
}
```

### `classCodes/{code}`

Lookup index for join.

```text
classId, schoolId, active
```

### `enrolments/{enrolmentId}`

```text
classId, schoolId, studentUid, status: invited|active|withdrawn,
joinedAt, ticketIdConsumed
```

Alternatively: `classes/{classId}/members/{studentUid}`.

### `accessTickets/{ticketId}`

Student entitlements (subscription access).

```text
studentUid, schoolId, subjectKey, tier,
status: available|consumed|expired,
consumedByEnrolmentId?, purchasedViaBillingId, createdAt
```

### `dailyContentLogs/{logId}`

Teacher-logged content that feeds revision.

```text
classId, teacherId, schoolId, date, subjects[], topics[], notes, createdAt
```

### `studentProfiles/{studentUid}`

Personalisation “character” / knowledge base (see PRODUCT.md).

```text
traits: { [traitKey]: { score, confidence, updatedAt } },
actionWeights: { [actionKey]: { weight, evidence, updatedAt } },
safety: { lastMajorChangeAt, sessionsSinceChange },
updatedAt
```

### `sessionResults/{sessionId}`

```text
studentUid, classId, schoolId, startedAt, endedAt,
items: [{ questionId, format, correct, responseMs, recalledFlag, ... }],
aggregates: { avgResponseMs, pctCorrect, pctRecalled }
```

---

## Cloud Functions (logical catalogue)

| Function | Trigger | Responsibility |
|---|---|---|
| `onSchoolRequestDecision` | Owner action / Admin write | Create school shell + invite `school_contact` |
| `onAllocationApproved` | Owner approve | Create Stripe customer/invoice; write `schoolBilling` |
| `stripeWebhook` | HTTPS | On `invoice.paid`, provision teacher seats + OTP emails; set school `active` |
| `createClass` | Callable (teacher) | Validate seats; create class + classCode index |
| `inviteStudents` | Callable (teacher) | Create Auth users; tickets; enrolments; send emails |
| `joinClassWithCode` | Callable (student) | Validate code + consume ticket + enrol |
| `completePasswordSetup` | Callable | Clear `mustResetPassword`; set username mapping |
| `onSessionCompleted` | Firestore write | Safe profile re-evaluation + metric rollups |

Privileged writes (Auth user create, Stripe, ticket consume) stay on the **server** (Admin SDK), not the client.

---

## Stripe integration notes

Because schools are invoiced after **your** approval (not self-checkout):

1. Store Stripe Customer id on `schools/{schoolId}`.
2. On allocation approval, create an Invoice with line items derived from seats + tiers.
3. Finalize & send invoice (`auto_advance` / send_invoice).
4. Listen for `invoice.paid` (and `invoice.payment_failed`) via webhook endpoint implemented as a Cloud Function.
5. Only then run teacher provisioning.

Optional: install Firebase Stripe extensions for parts of this; custom Functions are likely clearer for the **approve → invoice → provision** workflow.

---

## Security rules (intent)

Prototype principles (to be implemented later):

- Default deny.
- Authenticated access only.
- `request.auth.token.role` and `schoolId` gate reads/writes.
- Students read own profile/sessions; teachers read own classes + enrolments/metrics for those classes.
- School contacts read/write only their allocation drafts.
- Platform owner (or Admin SDK only) changes request/allocation decision fields.
- Clients cannot forge `accessTickets` or create Auth users.

Custom claims keep teacher/student checks efficient in rules without extra document lookups where possible.

---

## Indexes (expected)

Composite indexes will likely be needed for queries such as:

- `classes` where `teacherId == X` and `status == active`
- `enrolments` where `classId == X`
- `accessTickets` where `studentUid == X` and `status == available` and `subjectKey == Y`
- `sessionResults` where `classId == X` ordered by `endedAt`
- `schoolRequests` where `status == requested`

Exact index definitions will be generated when queries are implemented.

---

## Local / project setup checklist (when implementing)

1. Create or select a Firebase project (`firebase-basics` skill / CLI).
2. Enable **Email/Password** Authentication.
3. Create Firestore database; deploy security rules.
4. Upgrade to **Blaze**; configure Secrets for Stripe.
5. Implement Cloud Functions + Stripe webhook.
6. Configure authorised domains for the web app.
7. Never commit Stripe secret keys or service account JSON to git.

---

## Open items

- Firebase project ID / region selection
- Email delivery provider
- Whether `platform_owner` actions are a private admin web app or CLI/console scripts initially
- Soft vs hard enforcement of `mustResetPassword`
- Data residency / school privacy requirements (may affect region)

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-21 | Initial Firebase Auth/Firestore/Functions/Stripe architecture, collection sketches, and process flows documented. |
