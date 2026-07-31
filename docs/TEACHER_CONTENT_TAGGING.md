# Teacher Content Tagging UX (v1)

How teachers select curriculum content that drives student revision queues.

Related: [QUESTION_FORMATS_AND_METADATA.md](./QUESTION_FORMATS_AND_METADATA.md), [DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md), [CLASS_MANAGEMENT.md](./CLASS_MANAGEMENT.md).

---

## 1. Class context

- Content tags and session setup are **per class**.
- Teacher UI has a **class switcher** (dropdown at the top) listing classes they can access.
- Viewing, editing tags, and running sessions always apply to the **currently selected class**.

---

## 2. Selecting content (today / planned days)

Teachers pick curriculum nodes via:

1. **Hierarchy picker** — year → topic → sub-topic → (optional finer grain)
2. **Search bar** above (optional) — find nodes without only walking the tree

**Multiple nodes** may be selected for a given session/day (e.g. two sub-topics).

---

## 3. When tags can be set or changed

| Allowed | Rule |
|---|---|
| Ahead of time | Yes — including planning **Mon–Fri for the upcoming week** |
| Same day before start | Yes |
| Edit anytime | Yes, **until that class’s session has started** |
| After previous session ends | Yes — prepare the next one |
| After session has begun | **No** — tags/options for that run are locked |

**Cancel + restart:** Teacher may **cancel** an in-progress session and **start again** with different tags/options (new queue build for students). Exact cancel UX/permissions TBD in classroom-ops (e.g. confirm dialog, effect on student devices).

---

## 4. Link to session engine

- When a student starts (loading screen), the engine reads **this class’s tags for the active/planned session** plus profile/history ([DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md)).
- Changing next week’s plan does not affect a session that already started.
- Session length (20/30/40/custom) is also configured in this teacher flow (per day/session for the selected class) — see decision catalogue §2.2.

---

## 5. Open items

- Exact week-planner UI (calendar vs Mon–Fri list)
- Who counts as “supervisor” vs teacher for start/cancel rights
- Cancel-session behaviour on student iPads (force end + message)
- Whether planned days copy forward or must be set each week

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-27 | Hierarchy + search; per-class switcher; week planning; lock after start; cancel+restart; multi-node select. |
