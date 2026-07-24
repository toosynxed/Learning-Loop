# Class Management & Teacher Metrics

## Overview

Teachers create **classes** within their school’s paid allocation. Students join a class using a **class code** (or equivalent). Teachers can see who is in each class and view basic performance metrics.

Related flows: [AUTH_AND_ONBOARDING.md](./AUTH_AND_ONBOARDING.md).

---

## Creating a class

After a teacher has completed first-login setup:

1. Teacher creates a class using a seat/allocation linked to their school purchase.
2. Teacher sets class metadata, e.g.:
   - Class name / label
   - Subject(s) covered (tied to subscription tiers)
   - Optional year level / period metadata
3. System generates a **class code**:
   - **6-character alphanumeric** code (or equivalent)
   - Unique among active classes
   - Shareable with students for joining

### Student roster entry

When setting up (or expanding) a class, the teacher enters each student:

- First name
- Last name
- Email address

Submitting the roster triggers student invite emails (OTP flow). See auth docs.

Teachers may also share the **class code** for join flows where the student account already exists and holds a matching unused access ticket.

---

## Joining a class (students)

### Path A — Teacher-invited (primary)

1. Teacher submits student name + email.
2. Student receives email with OTP.
3. After first login / password setup, student is enrolled in that class.
4. Matching **access ticket** on the student account is consumed for that class’s subject/tier.

### Path B — Class code join

1. Student (already provisioned) enters the 6-character class code.
2. System validates:
   - Code exists and class is active
   - Student belongs to the same school (or is allowed cross-enrol — TBD)
   - Student has an unused access ticket for the class subject/tier
3. On success: enrol student; consume ticket.
4. Teacher roster updates to show the new student.

---

## Teacher class visibility

For each class, teachers can see:

- List of enrolled students (name, username/display, email as appropriate for school policy)
- Join / invite status (invited, activated, active)
- Basic metrics (below)

---

## Basic class metrics (v1)

Aggregated and/or per-student views for the teacher:

| Metric | Description |
|---|---|
| **Average response time** | Mean time to answer items (session- and/or class-level) |
| **% responses correct** | Correct answers ÷ total answered |
| **% recalled knowledge** | Share of responses tagged as recall of previously taught content (definition of “recalled” TBD in content/session model) |

These are **basic** operational metrics for classroom awareness — not the full personalisation analytics engine.

### Privacy / presentation notes

- Prefer aggregates for whole-class dashboards; show individual stats only where appropriate for teaching use.
- Exact retention and student-visible leaderboard rules TBD.

---

## Link to daily content logging

Teachers also log what content will be covered each day for a class. That logged content feeds student revision sets (see [PRODUCT.md](./PRODUCT.md)).

Class membership determines which students receive revision derived from that teacher’s logged content.

---

## Open items

- Class code expiry / rotation / regenerate behaviour
- Whether one student can be in multiple classes with the same teacher
- Exact definition of “recalled knowledge” metric
- Soft-delete vs archive for classes at end of term
- Maximum class size per subscription tier

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-21 | Class codes, roster invite, join rules, and basic teacher metrics documented. |
