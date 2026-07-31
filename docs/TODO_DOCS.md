# Documentation to-do (remaining specifications)

Cursor also tracks these as session todos. Check items off here as specs are written into `docs/`.

**Personalisation scope:** locked to **B — Hybrid pilot** ([DECISIONS.md](./DECISIONS.md) §6).

## Product / learning engine

- [x] Decision catalogue — [DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md)
- [x] Agent research prompt for peer-reviewed learning science — [research/AGENT_RESEARCH_PROMPT.md](./research/AGENT_RESEARCH_PROMPT.md)
- [x] v1 question format catalogue + required metadata tags — [QUESTION_FORMATS_AND_METADATA.md](./QUESTION_FORMATS_AND_METADATA.md) (affinity vocabulary / auto-tag heuristics still open)
- [x] Student learning-profile onboarding — [STUDENT_ONBOARDING.md](./STUDENT_ONBOARDING.md) (calibration quiz; item bank pending research)
- [x] Teacher content-tagging UX — [TEACHER_CONTENT_TAGGING.md](./TEACHER_CONTENT_TAGGING.md)
- [x] Session engine details — covered in [DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md) §§2–3 (refine later if needed)
- [ ] Generated-question save / review / promote workflow

## Systems & operations

- [ ] Platform-owner admin console (approve requests, allocations, trigger invoices)
- [ ] Email + notifications (OTP invites, invoice, failures, reminders)
- [ ] Classroom ops (start session for class, shared iPads, late join, device assumptions)
- [ ] Progress / history views + leaderboard rules (privacy defaults)
- [ ] Account lifecycle (rollover, transfers, seat replace, student leaves, support / password resets)

## Compliance & commercial

- [ ] Compliance & school reality (privacy/consent, primary student emails, accessibility, safeguarding, retention)
- [ ] Commercial / ops (tier catalogue, mid-year seats, failed payment, ticket reclaim, pilot vs paid)

## Keep in sync

- [ ] Update [FIREBASE_DATA_MODEL.md](./FIREBASE_DATA_MODEL.md) for content hierarchy, questions, sessions, generated-question review

## Suggested prompt order (when continuing)

1. ~~Decision catalogue + session engine~~ → [DECISION_CATALOGUE.md](./DECISION_CATALOGUE.md)  
2. ~~Question formats + metadata + teacher tagging~~ → [QUESTION_FORMATS_AND_METADATA.md](./QUESTION_FORMATS_AND_METADATA.md), [TEACHER_CONTENT_TAGGING.md](./TEACHER_CONTENT_TAGGING.md)  
3. ~~Student onboarding profile fields~~ → [STUDENT_ONBOARDING.md](./STUDENT_ONBOARDING.md)  
4. Classroom ops + progress/leaderboards  
5. Admin + email/notifications + account lifecycle  
6. Compliance (especially student emails)  
7. Commercial / ops  
8. Firebase data model update  
9. Generated-question review workflow (detail)  
10. Run learning-science research agent (incl. calibration quiz design)  
