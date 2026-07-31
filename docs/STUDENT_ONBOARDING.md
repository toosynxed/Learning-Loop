# Student Onboarding & Calibration (v1)

How a student profile is initialised and refreshed. Related: [DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md), [QUESTION_FORMATS_AND_METADATA.md](./QUESTION_FORMATS_AND_METADATA.md), [research/AGENT_RESEARCH_PROMPT.md](./research/AGENT_RESEARCH_PROMPT.md).

---

## 1. Model overview

Onboarding is primarily a **fixed ~10 minute preliminary / calibration quiz**, not a long preference form.

- Runs when a student account is **created/initialised for a class** (after purchase/allocation seats that class).
- Purpose: collect **meaningful interaction metrics** (formats, presentations, pace, success patterns) to seed the hybrid profile.
- Teacher **cannot** skip or change the quiz length/content — it is a **universal calibration** instrument for consistent initial metrics.

Normal end-of-day sessions then **reinforce or adapt** those priors under the usual safety gates ([DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md) §4).

---

## 2. When it runs (S1)

| Trigger | Rule |
|---|---|
| Initial | **Once per class** the student is assigned to |
| Subject coverage | If that class entitlement includes multiple subjects (e.g. Maths + Spelling), the quiz covers **all selected subjects** for that class — with **easy, metric-focused** items, not hard curriculum tests |
| Data split | Metrics that must differ by subject are stored **per subject**; shared traits stay **universal** (see §3) |

---

## 3. Profile layers (S2)

| Layer | Scope | Examples |
|---|---|---|
| **Universal** | One per student account | General pace, presentation lean, accessibility-related needs, cross-cutting format comfort |
| **Class / subject-specific** | Per subject (within class context as needed) | Topic/format success in Maths vs Spelling, subject reinforcement queues, subject difficulty comfort |

### Year progression re-assessment

When a student **keeps their account** and moves to the next school year:

- Run a **re-assessment quiz** similar in role to the initialisation quiz.
- **Reuse** existing personalised metrics as priors so the new quiz updates/refines rather than starting from zero.
- Exact timing (start of year / first login in new year level) TBD in account-lifecycle docs.

---

## 4. Quiz content (S3)

Blend of:

1. **Very simple subject-linked items** across the subjects entitled for that class — easy enough that the goal is **signal collection**, not stress testing knowledge.
2. A curated **generic problem-solving / interaction test set** aimed at learning-profile metrics (e.g. follow short instructions + drag a box into a cut-out, format probes, presentation variants).

**Authoring note:** You will create a dedicated calibration “test set.” The [research agent prompt](./research/AGENT_RESEARCH_PROMPT.md) should be extended/used to find **peer-reviewed guidance** on what kinds of tasks best yield reliable learning-profile / interaction metrics for primary-age learners (without relying on discredited hard “learning styles” matching claims). Findings → `docs/research/findings/`.

---

## 5. Length & control (S4, S6)

| Rule | Detail |
|---|---|
| Duration | **Fixed ~10 minutes** |
| Teacher control | **Cannot** alter length, content, or skip |
| Mandatory | **No defer** — calibration runs as part of class initialisation before normal revision use |

*(Exact “block until complete” UX for classroom rollout TBD in classroom-ops.)*

---

## 6. How results update the profile (S5)

| Phase | Behaviour |
|---|---|
| **Calibration (one-time larger update)** | Allowed to move profile priors **more than** a normal session — purpose is to create the initial representation |
| **Ongoing sessions** | Metrics **reinforce** or **adapt** that representation under normal caps (min evidence, max ~10%/session on preference layer, consistency gates, etc.) |

Same-session retry / reinforcement scoring rules from the decision catalogue still apply during later revision sessions; calibration quiz logging should feed the same history structures where possible.

---

## 7. Relationship to cold-start session mix

Decision catalogue: normal sessions with **no useful history** use **100% today’s tags**.

After calibration completes, the student **has** useful history/priors → normal **~50/50 today vs reinforcement** logic can apply once reinforcement candidates exist; until then, today-heavy mixes remain appropriate.

---

## 8. Open items

- Exact calibration item bank design (pending research findings)
- Affinity/difficulty tagging on calibration items
- Precise storage keys for universal vs subject-specific fields (Firebase sync)
- Re-assessment trigger UX at year rollover
- Whether calibration shows the same progress bar / light summary as normal sessions
- Multi-class student: one quiz per class even if subjects overlap — confirm no double-counting rules for universal layer

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-27 | Calibration quiz model: once per class, multi-subject coverage, universal vs subject split, year re-assessment, fixed 10 min, mandatory, one-time larger profile update. |
