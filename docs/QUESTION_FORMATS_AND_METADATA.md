# Question Formats & Metadata (v1)

Schemas and rules for the question bank used by the hybrid session engine.

Related: [DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md), [DECISIONS.md](./DECISIONS.md), [research/AGENT_RESEARCH_PROMPT.md](./research/AGENT_RESEARCH_PROMPT.md).

---

## 1. Formats (v1)

| Format key | Description | Scoring (v1) |
|---|---|---|
| `drag_drop` | Drag and drop interactions | By subtype + answer key |
| `multi_select` | Select all that apply | **All-or-nothing** (every correct option selected, no incorrect selected) |
| `dropdown_gaps` | Fill gaps via dropdown choices | All gaps correct |
| `text_enter` / `number_enter` | Free text or number entry | Normalised match (see §1.2) |

**Extensibility:** v1 ships only these formats, but the data model and renderer registry must make **adding a new format later** straightforward (format key + renderer + marking strategy + metadata).

### 1.1 Drag-and-drop subtypes

Stored as a **tag / field on the question** (not separate top-level formats):

| Subtype | Use |
|---|---|
| `categorise` | Sort items into boxes/categories |
| `order` | Put items in sequence |
| `match_pairs` | Match items into pairs |

All three are in scope for v1 authoring.

### 1.2 Text / number normalisation (v1)

Accept simple equivalents before compare:

- Trim whitespace
- Numbers: `4` ≡ `4.0` (and similar trivial numeric equivalence)
- Text: case-insensitive
- **Later / other subjects:** fuzzy/similar spelling tolerance (flag as future; define carefully per subject)

---

## 2. Required metadata (every question)

| Field | Required | Notes |
|---|---|---|
| Curriculum path | Yes | Year → topic → sub-topic → (optional finer grain) |
| Format | Yes | One of the v1 format keys |
| Drag-drop subtype | If `drag_drop` | `categorise` \| `order` \| `match_pairs` |
| Presentation variants | Yes | One or more display variants the engine can choose |
| Difficulty | Yes | Numeric **1–5** (see §3) |
| Base expected duration | Yes | Seconds; **pilot default ~30s** if not tuned yet — still stored so it can be changed later |
| Learning / presentation affinity tags | Yes | Helps best-fit + probing; assignment method TBD (research + optional script + manual verify) |
| Answer key / marking rules | Yes | Driven by format (and subtype); v1 binary correct/incorrect. Future: multi-mark items by difficulty/components |

### 2.1 Optional / later fields (not required for pilot authoring)

| Field | Status |
|---|---|
| Skill IDs | Optional later — useful for finer reinforcement beyond question-id |
| Common misconceptions | Optional later — richer remediation |
| Accessibility notes | Optional later — important for compliance pass; not blocking first Maths bank |

**Recommendation:** leave these **optional** for the Year 2 Maths pilot; add when authoring capacity allows.

---

## 3. Difficulty (1–5)

- Use a **numeric 1–5** scale (not only easy/medium/hard labels).
- Enables session targets such as **average difficulty ≈ X** matched to the student’s current ability / recent performance (engine decision catalogue: appropriate challenge).
- **How to assign initially:** uncertain — use research findings + classroom trial; may run a **helper script** over the question bank to propose ratings from research heuristics, then **manual verify**. Students never see the number.

---

## 4. Affinity / “best learning” tags

Purpose: match presentation/format preferences in the student profile.

**Assignment (v1 process idea):**

1. Research pass (peer-reviewed patterns — see research agent prompt).
2. Optional backend/script proposes tags from format + content features.
3. Human (you) verifies before questions go live.

Exact taxonomy of affinity tags TBD after research (keep tags small and explainable).

---

## 5. Marking

- v1: **correct / incorrect** per item (multi-select all-or-nothing; gaps all correct; normalised enter; drag-drop by subtype key).
- Future: items may be worth different marks by difficulty/components — design answer payloads so marks can be added later without rewriting the bank.

---

## 6. Open items

- Final affinity-tag vocabulary  
- Heuristics / script for proposing difficulty and affinity  
- Numeric equivalence edge cases (fractions, ratios for later Maths topics)  
- Spelling-tolerance policy when non-Maths subjects arrive  
- Teacher tagging UX → see Round 3 / upcoming section or `TEACHER_CONTENT_TAGGING.md`

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-27 | v1 formats, subtypes, normalisation, required metadata, difficulty 1–5, default duration ~30s, optional fields deferred. |
