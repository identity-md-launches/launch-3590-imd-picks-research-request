# IMD PICKS research — Stage 1 (stats specialist)

**Question:** what does current stats/form/H2H/schedule/availability evidence say about 4 fixtures on 2026-12-02?
- Sunderland at Liverpool
- Nottingham Forest at Hull City
- Crystal Palace at Chelsea
- Real Madrid at Real Sociedad

**Deliverable:** `specialist-stats.md`. It has one `## N. <Away> vs <Home>` section per event and ends with `## Agent`.

**Limits:**
- Stats only. No odds, probabilities or EV; those belong to stages 2 and 3, which have not run.
- Sources are ESPN public API endpoints, retrieved 2026-12-02T12:00–12:01Z.
- Injury, lineup and xG data were not available from a reliable current source and are marked UNKNOWN.
- Facts, derived numbers, inferences and unknowns are labelled separately.
- Nothing here guarantees any outcome.

---

# IMD PICKS research, Stage 2 (markets specialist)

**Question:** which betting markets and prices are observable for the same 4 fixtures, and how have they moved?

**Deliverable:** `specialist-markets.md`. It has the same `## N.` event sections as stage 1 and ends with `## Agent`.

**Limits:**
- Prices and markets only. No probabilities, EV or picks; those belong to stage 3, which has not run.
- Sources are the ESPN odds and propBets feeds (DraftKings open/current plus a bet365 snapshot), retrieved 2026-12-02T12:04–12:05Z. DraftKings' own API returned 403 and was not bypassed. bet365 is absent for event 4.
- DK prop prices are stale (6–9 days, with inconsistent timestamps) and are marked STALE. Markets with unlabelled sides (team totals, BTTS) are excluded.
- DNB and alternate Asian handicaps were not observed.
- Every price must be re-quoted before kick-off. Nothing here guarantees any outcome.
