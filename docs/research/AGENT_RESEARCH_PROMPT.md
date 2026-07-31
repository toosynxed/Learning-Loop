# Agent research prompt — learning science evidence base

Use this prompt when an agent should gather **peer-reviewed scientific / medical / educational psychology evidence** to inform Learning Loop product decisions (personalisation, reinforcement, spacing, question design, etc.).

The goal is **scientific backing for methods**, not marketing blogs or SEO education sites.

---

## Agent instructions (copy into the agent task)

You are researching evidence for a primary-school (Kindergarten–Year 6, Australia) **end-of-day revision / reinforcement** app. Students complete a continuous online session (~30–45 min) with adaptive question selection. Personalisation uses learning preferences, performance history, and spaced re-practice of missed items. v1 uses a **hybrid** rules + priors system; later a predictive model may be added.

### What to find

Peer-reviewed findings relevant to:

1. **Spaced repetition / distributed practice** vs massed practice for long-term retention in children
2. **Retrieval practice / testing effect** (quiz-style recall vs re-reading)
3. **Interleaving** topics vs blocking one topic in a single session
4. **Desirable difficulties** and adaptive difficulty (when harder helps vs when it harms)
5. **Multimedia / dual coding** (images + text) — benefits and overload risks for young learners
6. **Worked examples, hints, scaffolding** — fading support; when hints help or hurt
7. **Feedback timing** (immediate vs delayed) for primary-age learners
8. **Learning styles hypothesis** (visual/auditory/etc. matching) — what evidence supports or **refutes** matching instruction to “styles”
9. **Mastery learning** and re-testing after errors (including short reappearance after a later correct answer)
10. **Session length / fatigue** in primary classrooms for cognitive tasks
11. Anything on **neurodiversity / learning difficulties** (e.g. dyslexia, ADHD, working memory) and adaptive digital practice — only from reputable clinical or education research

### Source rules (strict)

**Prefer:**

- Peer-reviewed journal articles
- Meta-analyses and systematic reviews
- Academic books / handbook chapters from university presses
- Preprints only if clearly labelled and from known archives (e.g. PsyArXiv), and note lower certainty
- Official guidance from recognised bodies when tied to cited evidence (e.g. EEF, AERO) — secondary to primary studies

**Reject / ignore for “evidence” claims:**

- Commercial edtech blogs, Medium posts, LinkedIn articles
- Unreferenced teacher blogs and “top 10 tips” listicles
- Vendor white papers without independent peer review
- Popular science summaries unless you then open the **original paper** they cite

### How to search

Use queries that surface academic literature, for example:

- Google Scholar, PubMed, ERIC, PsycINFO-style terms
- Include terms: `meta-analysis`, `systematic review`, `randomized`, `primary school` / `elementary`, `retrieval practice`, `spaced practice`, `interleaving`
- Prefer recent reviews (e.g. last 15–20 years) but include classic foundational papers when still cited

### Output format

Produce a markdown report under `docs/research/findings/` with:

1. **Executive summary** (what is well-supported vs contested for our product)
2. **Per topic** (use the numbered list above):
   - Claim relevant to Learning Loop
   - Evidence strength: strong / moderate / weak / contested / refuted
   - Key citations (authors, year, title, venue, DOI or stable URL if available)
   - Implication for product design (1–3 concrete bullets)
3. **Implications mapped to our decision catalogue** (difficulty, format, presentation, reinforcement of errors, time-fit, scaffolding, generated questions)
4. **Open questions / gaps** where science does not give a clear answer for K–6 digital revision
5. **Do not overclaim** — if “learning styles matching” is weakly supported or refuted, say so clearly; the product can still offer multiple *presentation options* for accessibility and preference without claiming style-matching science

### Quality bar

- At least one meta-analysis or systematic review where the topic has one
- Distinguish **adult / university** findings from **children / primary** findings
- Flag when evidence is mostly lab studies vs classroom RCTs

---

## Suggested first research run (product-critical)

Priority order for the first pass:

1. Retrieval practice + spaced repetition (core to “end of day reinforcement”)
2. Re-practice after errors / mastery
3. Learning styles matching (so we don’t build on a false claim)
4. Adaptive difficulty / scaffolding
5. Interleaving vs blocking within a 30–45 min session
6. Multimedia presentation for primary maths
7. **Calibration / diagnostic quiz design for primary learners** — what task types yield reliable interaction and preference-related metrics (formats, instructions-following, pace) without high curriculum difficulty; distinguish valid measurement from discredited learning-styles instruments

---

## Document history

| Date | Notes |
|---|---|
| 2026-07-24 | Initial agent research prompt for peer-reviewed evidence base. |
