# Product Decisions (Critical Path)

Decisions captured before development. Related: [PRODUCT.md](./PRODUCT.md), [CLASS_MANAGEMENT.md](./CLASS_MANAGEMENT.md), [FIREBASE_DATA_MODEL.md](./FIREBASE_DATA_MODEL.md).

---

## 1. Platform

| Decision | Detail |
|---|---|
| Clients | **Web** and **iOS (iPad)** |
| Connectivity | **Online only** — full network connection required; no offline mode in v1 |

---

## 2. Revision session behaviour

| Decision | Detail |
|---|---|
| Duration | Students work for the **full** session length (target classroom block ≈ 30–45 minutes; exact length configurable later) |
| Pausing | **No pausing** |
| Timers | **No visible timers** for students |
| Flow | Continuous questions for the whole duration |
| Adaptation during session | Question selection **changes over the session** based on factors such as **time remaining**, **recent interaction trends**, student profile, and content tagged as covered |

Teacher content tagging: teachers choose (at the start of the day, and may **change anytime**) what content is / will be / has been covered. That tagged set drives which question pools are eligible for the session.

---

## 3. Content & question pipeline

### Authoring approach (near term)

- Product owner **manually creates** a test content/question set for **Maths**.
- Later: expand subjects, years, and topics.

### Curriculum hierarchy (Australia, primary)

```text
Year (Kindergarten → Year 6)
  └── Topic
        └── Sub-topic
              └── (optional) finer grain: equations / ideas / skills
```

### Teacher role

- Teachers **tag / select** content that will be or has been covered (not author the full question bank themselves in v1).
- Tags map onto the hierarchy above so the app knows which pools are in scope.

### Question banks

Behind each tagged node: **extensive question sets** across many formats.

Each question should carry metadata tags to support selection, for example:

| Metadata | Purpose |
|---|---|
| Best-suited learning styles / presentation modes | Match to student profile |
| Difficulty rating | Challenge calibration |
| Expected average duration | Fit questions into remaining session time |
| (Additional tags TBD) | Format, topic links, accessibility notes, etc. |

### Generated questions

- The app **may generate customised variants** from bank questions when it judges a generated item would fit the student better than existing bank items.
- Generated questions can be **saved** to a review collection, checked (human/process TBD), and optionally promoted into the official question sets.

---

## 4. Decision / personalisation system (intent)

Desired direction: a **somewhat automated, predictive** system (e.g. model that learns from student profile + interaction history) that produces realistic profile requirements and session decisions — **not only hard-coded if/else rules**.

**Implementation note:** This is the long-term target. For early pilots with little data, a hybrid is typical: hand-authored priors + gradual learning, then stronger predictive models as data grows. Exact v1 depth still to confirm (see explanation of “v1 personalisation scope” in chat / below once decided).

---

## 5. Subject rollout

| Stage | Scope |
|---|---|
| **Test / pilot content** | **Maths only** — initially **a single Year 2 topic** (manually authored) |
| **Growth path** | Multiple subjects, topics, and years — **Kindergarten → Year 6 (Australia)** |

---

## 6. v1 personalisation scope

**Decision: B — Hybrid pilot.**

- **v1:** onboarding + question metadata + rule/prior-based selection; safety-gated profile updates; rich interaction logging.
- **Later:** train / plug in a predictive model using pilot data, behind the same “pick next question / update profile” interfaces.
- **Long-term intent (section 4)** remains: automated, predictive personalisation — B is the path to get there without a weak model on day one.

---

## Deferred topics (remind later)

Not decided in this pass — to cover in a **later prompt**:

- Important systems not specified yet (admin console, email, notifications, account lifecycle, etc.)
- Compliance & school reality (privacy, student emails, accessibility, safeguarding)
- Commercial / ops gaps (tiers, mid-year seats, failed payment, ticket reclaim)
- Remaining “clarify now vs defer” items from the gap analysis

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-21 | Platform, session behaviour, content/question pipeline, decision-system intent, Maths Year 2 pilot scope recorded. |
| 2026-07-21 | Locked §6 to **B — Hybrid pilot** personalisation scope. |
