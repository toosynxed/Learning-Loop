# Decision Catalogue (v1 — Hybrid Pilot)

What the Learning Loop hybrid engine is allowed to decide, when, and with which constraints.

Related: [DECISIONS.md](./DECISIONS.md), [PRODUCT.md](./PRODUCT.md), [DECISION_CATALOGUE_WIP.md](./DECISION_CATALOGUE_WIP.md) (walkthrough notes), [research/AGENT_RESEARCH_PROMPT.md](./research/AGENT_RESEARCH_PROMPT.md).

**Personalisation scope:** B — Hybrid pilot (rules/priors + logging now; predictive model later).

---

## 1. Decisions the engine makes

| ID | Decision | When | v1 |
|---|---|---|---|
| D-DIFF | Next item **difficulty** | At queue build; may bias remaining picks from in-session trends | Yes |
| D-FMT | **Question format** (drag-drop, multi-select, dropdown gaps, text/number enter) | Queue build + ~20–25% probe slots | Yes |
| D-PRES | **Presentation variant** on the question | Per item when serving | Yes |
| D-TOPIC | **Today’s tagged content** vs **reinforcement** mix | Queue build (~50/50; cold start 100% today) | Yes |
| D-TIME | **Soft time fit** (prefer shorter items; adjust queue **tail**) | Queue build + mid-session as pacing drifts | Yes |
| D-RETRY | **Same-session requeue** after an incorrect answer | Immediately after wrong answer (if enough time left) | Yes |
| D-GEN | **Generate** a bank variant for human review (not live to students) | Background / post-selection pipeline | Yes — hold for review |
| D-SCAF | Scaffolding (hints, fewer distractors, stepped items) | — | **No (v1)** |
| D-PROF | **Profile / weight updates** after session | End of session | Yes — gated |
| D-ITEM | **Item reinforcement scores** | After each answer + end of session | Yes — faster layer |

---

## 2. Session planning & runtime

### 2.1 Start (loading screen)

When the student starts a quiz:

1. Read **teacher-tagged content for the day** and **session length** (teacher-set).
2. Read student **profile**, **question history**, and **reinforcement scores** (if any).
3. Build a **preselected queue** sized to fill the session using timing estimates.
4. Target mix: **~50% today / ~50% reinforcement**, slight lean to past errors when borderline.  
   **Cold start (no useful history):** **100% today’s tags**.

### 2.2 Session length (teacher)

Per day (or session setup): dropdown **20 / 30 / 40 minutes**, plus optional **custom** duration.

### 2.3 Timing estimates

| Source | Use |
|---|---|
| Bank **base expected duration** per question | Default / cold start |
| **Per-student average** by format (and related dimensions) | Override base only after **data gates** pass |

**Data gates:** user-specific timing must not override base values until there are **enough meaningful samples** for that student + format (avoid sparse, high-variance early data). Exact threshold tunable; start from the same spirit as preference gates (§4) — prefer waiting for a stable average over reacting early.

### 2.4 Mid-session queue behaviour

- Queue is **mostly stable**.
- **Soft time-fit** mainly **cuts or swaps the queue tail** (last few upcoming items) as real pacing drifts.
- **Exception — same-session retry (D-RETRY):**
  - If the student answers **incorrectly** and **enough time remains** (more than a few minutes and remaining queue to absorb a swap): insert/swap that item (or a close variant) into a later slot so they can try again **in the same session**.
  - If **little time left** (≈ a few minutes): **do not** force same-session retry; mark for **future reinforcement**.
- Progress bar total may change after an answer is submitted when the planned queue length changes.

### 2.5 End of session

- **Clock end:** student **finishes the current question**, then session ends; unstarted queue items are dropped.
- Teacher may **end early** for the class/session from the teacher control menu.
- **Student:** light end summary (e.g. session complete + simple counts) — **no difficulty labels**.
- **No pause; no visible countdown timer; no difficulty labels** during the session.
- **Do show:** top **progress bar** (rescales if planned total changes, after submit).

### 2.6 Teacher visibility (session insights)

After each session (and in history):

- **Initial past-session view (per student):** correct vs wrong counts, total time, **general overview / insights** for that session.
- **Drill-down:** optional view of **each question** in that session.
- Insights should support light explainability (e.g. format patterns) without exposing internal difficulty labels to students.

Teacher shell (direction): menu with class list, today’s content, active sessions (monitor / end early), etc. — detail in classroom-ops doc.

---

## 3. Selection priorities (when goals clash)

| Rank | Goal |
|---|---|
| 1 | Fill the session + soft time fit (including tail adjust) |
| 2 | ~50/50 today vs reinforcement (cold start = 100% today; slight lean to past errors) |
| 3 | Appropriate challenge (in-session + overall trends) |
| 4 | Best-fit format/presentation, with **~1 in 4–5** probing variety so the profile stays current |

---

## 4. Profile safety (D1) — locked defaults

Applies especially to **format / presentation preference weights**. Timing and item-reinforcement layers may update faster (§5) but still use minimum-sample gates.

| Control | v1 default | Notes |
|---|---|---|
| Min evidence before preference weights move much | **~8–10** answered items for that signal (format/presentation) | May require **more** if data are noisy or insufficient for a meaningful representation of reality — gate on quality/stability, not only raw count |
| Max move per session (preference layer) | **~10%** of full scale toward new evidence | Professional balance: adapts within weeks, one bad day cannot flip the profile |
| Large direction change | Same direction across **~3 sessions** (or equivalent evidence) before a large shift | Protects against one-off classroom days |
| Confidence | Low confidence → slightly larger allowed moves; high confidence → tighter | New students personalise sooner; stable students stay stable |
| Old evidence | **Decay**, don’t wipe from a single session | — |

**Rationale for 10% / 3 sessions:** common for education products that must look trustworthy to teachers: responsive enough for a term-long pilot, conservative enough that a single tired Friday does not redefine the learner.

Tunable after pilot / research; the **rules** are fixed for v1 architecture.

---

## 5. Fast vs slow learning layers

| Layer | Speed | Examples |
|---|---|---|
| **Faster** | Updates with smaller N / sooner | Per-format **timing** averages; **item reinforcement scores**; same-session retry flags |
| **Slower** | Needs more evidence + caps above | Format/presentation **preference** weights; durable “what works for this student” traits |

### 5.1 Item reinforcement scoring (v1 direction)

Use a per-student **item (or skill-linked) reinforcement priority / weight**, not only binary wrong/right.

| Pattern | Effect on reinforcement priority (direction) |
|---|---|
| Wrong, then **correct later in the same session** | Still scheduled for light future reinforcement (consolidation), but **lower priority** than unresolved errors |
| Wrong **twice** (same or across sessions) without a solid later success | **Higher** priority than wrong-once-then-correct |
| Wrong once, no same-session retry (ran out of time) | Queued for **future** reinforcement at normal/high urgency |
| Correct after prior errors, then optional **1–2** later reappearances | Consolidation; priority drops after successful spaced reviews |

Exact numeric formula TBD (research + pilot tuning). Principle: **unresolved and repeated errors outrank “got it wrong then fixed it today.”**

---

## 6. Question formats & generation (catalogue pointers)

**v1 formats:** drag and drop; multi-select; drop-down gaps; text enter / number enter.

**Presentation:** multiple display variants per question; engine picks best fit (+ probes).

**Generation:** may create customised variants from bank items → **hold for review** → optional promote to bank. Students never see unreviewed generated items in v1.

Detailed format/metadata schemas: see upcoming question-format doc.

---

## 7. Explicitly out of scope for v1 engine

- Scaffolding (hints, stepped support, reduced distractors)
- Live AI questions served to students without review
- Full predictive/neural decision model (destination remains; hybrid rules first)
- Showing difficulty labels or source tags (today vs reinforcement) to students

---

## 8. Open tuning knobs (not blockers)

- Exact sample counts for timing gates vs preference gates  
- Exact reinforcement formula and spacing intervals  
- Exact “few minutes” threshold for skipping same-session retry  
- Probe rate fine-tune (1/4 vs 1/5)  
- Custom session duration min/max bounds  

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-27 | Formal v1 catalogue from walkthrough: selection, session runtime, D1 safety defaults, same-session retry, reinforcement scoring direction, teacher/student summaries. |
