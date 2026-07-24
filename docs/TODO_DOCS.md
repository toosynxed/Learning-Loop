# Documentation to-do (remaining specifications)

Cursor also tracks these as session todos. Check items off here as specs are written into `docs/`.

**Personalisation scope:** locked to **B — Hybrid pilot** ([DECISIONS.md](./DECISIONS.md) §6).

## Product / learning engine

- [ ] Decision catalogue — what the hybrid engine chooses next (format, difficulty, topic mix, time fit, scaffolding, etc.)
- [ ] v1 question format catalogue + required metadata tags per question
- [ ] Student learning-profile onboarding fields (who fills them; how they seed priors)
- [ ] Teacher content-tagging UX (daily tags, change anytime, hierarchy selection)
- [ ] Session engine details (duration config, no-pause, no visible timer, time-remaining adaptation, completion)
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

1. Decision catalogue + session engine  
2. Question formats + metadata + teacher tagging  
3. Student onboarding profile fields  
4. Classroom ops + progress/leaderboards  
5. Admin + email/notifications + account lifecycle  
6. Compliance (especially student emails)  
7. Commercial / ops  
8. Firebase data model update  
