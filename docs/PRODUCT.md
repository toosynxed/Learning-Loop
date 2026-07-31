# Learning Loop — Product Documentation

## Overview

Learning Loop is a professional classroom application for **end-of-day learning reinforcement** in primary schools. It is intended for a short **30–45 minute** session where students complete a revision activity based on content from that day and previous days.

The product is designed for **all students**, not only those with learning disabilities or impairments. Everyone learns differently; the app personalises presentation, question types, and interaction patterns so each student gets a learning experience tailored to how they learn best.

Initial release target: a **small subset of schools** (pilot), with the goal of becoming a real, releasable product.

### Related docs

| Document | Contents |
|---|---|
| [DECISIONS.md](./DECISIONS.md) | Critical pre-build decisions (platform, sessions, content, personalisation intent) |
| [DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md) | What the hybrid engine decides in v1 (selection, safety, session runtime) |
| [AUTH_AND_ONBOARDING.md](./AUTH_AND_ONBOARDING.md) | School request → allocation → Stripe invoice → teacher/student OTP onboarding; subscriptions & access tickets |
| [CLASS_MANAGEMENT.md](./CLASS_MANAGEMENT.md) | Classes, class codes, roster invites, teacher metrics |
| [FIREBASE_DATA_MODEL.md](./FIREBASE_DATA_MODEL.md) | Firebase Auth/Firestore/Functions/Stripe architecture and data flows |

---

## Core Purpose

- Reinforce recently taught knowledge through short daily revision.
- Help new learning stick by revisiting content soon after it is taught.
- Provide a **personalised** experience that adapts to each student’s learning style, needs, and performance over time.
- Support teachers by using the content they plan and log as the source of student revision.

Content selection: teachers **tag covered / to-be-covered** curriculum nodes; the app serves questions from tagged banks for the full session duration (see [DECISIONS.md](./DECISIONS.md)).

---

## Users & Interfaces

### Student interface

Students complete personalised revision sessions. The app adapts:

- View and presentation style (e.g. visual images, plain text, bullet-point summaries)
- Question / interaction types (e.g. drag-and-drop categorising, dropdown fill-in-the-gaps)
- Other factors driven by the student’s profile and recent performance

Students join classes via teacher invite and/or a **class code**. Login is **email + password**; username is for display and tracking only.

### Teacher interface

Teachers can:

- Create classes and share a **6-character alphanumeric class code**
- Enrol students (first name, last name, email) and see who is in each class
- View basic metrics (e.g. average response time, % correct, % recalled knowledge)
- Log what content will be covered each day (source material for student revision)

Teachers cannot self-signup; accounts are provisioned after the school’s paid onboarding flow.

### School contact / allocation portal

Schools do not self-serve full signup. After you approve an initial request, a school contact uses a limited portal to allocate classes, seats, and subscription tiers before invoicing. Details: [AUTH_AND_ONBOARDING.md](./AUTH_AND_ONBOARDING.md).

### Platform owner (you)

- Approve or deny school access requests
- Approve or deny detailed seat/tier allocations
- Trigger invoicing (Stripe) and post-payment provisioning

---

## Access Control & Commercial Model (summary)

1. School contacts you with seat counts and desired access.
2. You approve → school allocation portal.
3. School submits class/seat/tier plan → you approve.
4. Stripe invoice calculated from allocations and subscription tiers → school pays.
5. Paid teacher bootstrap accounts issued (OTP) → teachers set password + username.
6. Teachers create classes and invite students (OTP to student email) → students set password + username.
7. Student **subscription access tickets** sit on the student account; joining a class for a covered subject **consumes** a ticket.

Paid subscription tiers for different subject access will be defined later. Billing is intended to use your existing **Stripe** account (invoices for schools).

---

## Personalisation Model

### Student profile (“character” / knowledge base)

Each student has a semi-personal profile built from:

1. **Onboarding** — initial identification of learning styles, requirements, disabilities/impairments, and related factors.
2. **Ongoing interaction analysis** — continuous update from how the student responds to different question types, formats, and scenarios.
3. **Strength mapping** — learning which topics, subjects, and presentation formats are true strengths for that student.

The profile must stay **valid and up to date** as the student’s needs change while they learn.

### Learning / decision model

The application must include a learning model that can:

- Identify patterns in student behaviour and performance
- Make intelligent decisions from historical trends
- Form future predictions based on multiple per-student factors that change over time
- Maximise engagement and learning benefit through highly personalised experiences

Specific decisions the system should make will be defined later.

### Post-session re-evaluation (with safety controls)

After every revision session, the student profile should be re-evaluated.

**Safety requirement:** a single session (one-off result or unusual event) must not completely overturn the profile with incorrect assumptions. Updates should be gradual, evidence-weighted, and protected by stability controls (e.g. confidence thresholds, minimum evidence before large changes, smoothing rather than hard resets).

---

## Personalisation Design Approach

### Cold start vs pilot data

| Approach | Outcome |
|---|---|
| **No prior training / cold start** | App can still personalise via onboarding + rules + per-student adaptation. Early sessions for new students are weaker until enough individual data exists. |
| **Pilot with real students** | Produces better default priors for new profiles, validates which formats help which needs, and improves reliability before wider release. |

**Decision:** The product can function without pre-training, but **not at the same efficiency or reliability**. A pilot is **strongly recommended** before claiming strong personalisation at scale.

Recommended sequence:

1. Ship v1 with **hand-authored priors** (requirement → action mappings).
2. Run a **pilot** to validate and reweight those priors.
3. Use aggregated, privacy-safe trends as **starting priors** for new students — always overridden by that student’s own data over time.

### Category → action → weighted combination

A practical and preferred early architecture:

1. **Traits / requirements**  
   Examples: responds well to images; fast recall with bullet points; needs lower reading load.

2. **Actions / personalisations**  
   Examples: prefer image-led prompts; use bullet summaries; use drag-and-drop categorising.

3. **Weights + evidence**  
   How strong the trait appears to be, how confident the system is, and how effective each action has been for *this* student.

**Why this approach:**

- Explainable to teachers and specialists (“why did we show images?”)
- Shipable before large ML training datasets exist
- Natural handling of combinations: many signals → one ranked list of approaches
- Fits safety needs: update weights slowly; do not flip traits on a single session

**Design cautions:**

- Prefer **soft scores + confidence**, not permanent binary labels (“visual learner forever”).
- Do not let one session dominate profile changes.
- The best action for a single trait alone may not be best in combination — resolve conflicts via weighted ranking.

Suggested early technical shape:

- Rules / priors for cold start
- Gradual per-student updates after each session (e.g. smoothing / confidence-gated updates)
- Optional ML later, only where enough data exists (e.g. predicting which format will succeed next)

---

## Example Learning Differences (non-exhaustive)

Students may learn best from different presentation styles, such as:

- Visual images
- Plain text
- Dot-point / bullet summaries

And from different question formats, such as:

- Drag-and-drop categorising
- Dropdown fill-in-the-gaps
- (Additional formats to be defined)

---

## Technical Direction (summary)

- **Clients:** Web + iOS (iPad); **online only**.
- **Database / backend:** Firebase (Authentication, Cloud Firestore, Cloud Functions).
- **Payments:** Stripe invoicing for school subscriptions after allocation approval.
- **Content:** Hierarchical curriculum (K–6 AU) with tagged question banks; Maths Year 2 single-topic test set first.
- Full collection sketches, process flows, and security intent: [FIREBASE_DATA_MODEL.md](./FIREBASE_DATA_MODEL.md).
- Critical decisions log: [DECISIONS.md](./DECISIONS.md).

---

## Open Items (to specify later)

- Explicit decision catalogue (what the hybrid engine chooses each next question) — see DECISIONS.md §6 (**B — Hybrid pilot** locked)
- Detailed learning-style onboarding fields and profile schema
- Exact safety-control parameters for profile updates
- Generated-question review/promotion workflow
- Privacy, data retention, and school compliance requirements
- Pilot school process and success metrics
- Subscription tier catalogue and pricing
- Access-ticket transfer rules when students change classes
- Exact definition of “recalled knowledge” for teacher metrics
- Important systems, compliance, and commercial/ops gaps (deferred to a later prompt)

---

## Document History

| Date | Notes |
|---|---|
| 2026-07-21 | Initial product intent, interfaces, personalisation model, safety controls, pilot/cold-start guidance, and category→action weighting approach documented from product definition discussions. |
| 2026-07-21 | Added classes/metrics, school-gated onboarding & Stripe billing summary, Firebase direction; linked dedicated auth, class, and Firebase docs. |
| 2026-07-21 | Linked DECISIONS.md; recorded Web+iPad online-only, full-duration adaptive sessions, tagged Maths content banks, predictive decision intent. |
