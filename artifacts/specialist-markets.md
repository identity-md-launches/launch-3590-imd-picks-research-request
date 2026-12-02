# IMD PICKS: Stage 2 of 3, Markets Specialist Report

Request: 4 events on 2026-12-02 (all times UTC). This stage covers **markets, prices and price movement only**. As instructed, it runs in its own seat and does **not** use the stage-1 stats report. It gives **no** win probabilities, EV or picks; the stage-3 risk reviewer computes those. Where this report states an "implied" or "no-vig" number, that is arithmetic on the price, not a forecast.

## Sources and retrieval

| Key | What | URL pattern | Retrieved (UTC) |
|---|---|---|---|
| ODDS-{id} | ESPN odds feed: DraftKings game lines (open and current) and a bet365 snapshot (1X2, double chance, goal line, goalscorer lists) | `https://sports.core.api.espn.com/v2/sports/soccer/leagues/{league}/events/{id}/competitions/{id}/odds` | 2026-12-02T12:04Z |
| PROPS-{id} | ESPN copy of DraftKings prop markets, with a per-item `lastUpdated` stamp | `.../odds/100/propBets?limit=500&page=1..3` | 2026-12-02T12:04–12:05Z |
| SUM-{id} | ESPN match summary; its pickcenter lists DraftKings only | `https://site.api.espn.com/apis/site/v2/sports/soccer/{league}/summary?event={id}` | 2026-12-02T12:04Z |
| DK-direct | DraftKings' own content API (`sportsbook-nash.draftkings.com`) | returned **HTTP 403**. Treated as a geo or access block and **not bypassed** | 2026-12-02T12:05Z |

Quote URLs: for DraftKings this is the event page taken from ESPN's bet-slip deep link (`sportsbook.draftkings.com/event/{dkEventId}`). For bet365 it is the bet-slip deep link that ESPN publishes for each outcome. Both books are geo-restricted, so a link may not open from every location. I did not open either book directly.

**Labels**
- **FACT** means read directly from a source above.
- **DERIVED** means arithmetic on FACT prices. Implied = 1/decimal. Overround = Σ(1/decimal) − 1. No-vig = (1/decimal)/Σ, i.e. proportional margin removal.
- **INFERENCE** means my reading of the market. It is not a probability for pricing.
- **UNKNOWN / not observed** means no reliable observed price exists.

**Timestamps.** The DraftKings and bet365 game-line objects carry no quote timestamp, so "Observed" is the retrieval time, 2026-12-02T12:04Z. DraftKings shows an *open* and a *current* price, which gives the movement column. bet365 is a single snapshot, so its movement is **not observed**. Prop items carry `lastUpdated`. Many of those are 6–9 days old. A few are *later* than the retrieval time (for example 2026-12-02T13:28Z seen at 12:04Z), which suggests ESPN's prop timestamps are not reliable UTC. Treat all prop prices as **stale until re-verified**.

**Settlement.** Every market below settles on 90 minutes plus stoppage time. Extra time and penalties are excluded; neither applies to league matches. Half-goal lines (x.5) cannot push. Whole lines (e.g. 3.0) refund the stake on an exact landing. Quarter lines (e.g. 2.25) split the stake across the two neighbouring lines, so they can produce half-win or half-loss. Stage 3 must use the win/halfWin/push/halfLoss/loss EV form for any whole or quarter line.

**Market inventory, all events**

| Market family | Status | Why |
|---|---|---|
| Winner (1X2) | AVAILABLE | DraftKings (open and current) plus bet365 (snapshot). Not available from bet365 for event 4 |
| Double chance | AVAILABLE (bet365, events 1–3); DK version STALE | bet365 snapshot. The DK prop copy dates from 11-23/11-26 and its side labels are inferred |
| Draw no bet | UNAVAILABLE: not observed | Neither feed carries DNB, and I did not quote a synthetic DNB as a price |
| Handicap / spread | AVAILABLE (DK half-goal lines, one line per event) | Other Asian handicap lines (0, ±0.25, ±0.75, …): **not observed** |
| Totals | AVAILABLE (DK half line plus bet365 Asian goal line) | Alternate lines: not observed |
| Team totals | EXCLUDED | The DK prop feed lists them, but the over/under side is **not labelled** and the data is from 11-23 |
| BTTS | EXCLUDED | The DK prop feed gives two prices with **no Yes/No label** (11-23 data) |
| Halves / periods (1H, 2H 1X2) | STALE (observed, team-labelled) | DK prop copy last updated 11-23 (EPL) or 11-26 (LaLiga). Re-verify before any EV |
| 1H totals, 1H team totals, BTTS by half | EXCLUDED | Side not labelled, and stale |
| Sets/games, rounds/duration | NOT APPLICABLE | Football |
| Player props: anytime goalscorer | AVAILABLE with caveats | bet365 snapshot plus DK copy (last updated 11-30). Lineups are unconfirmed |
| Player props: shots, tackles, cards etc. | EXCLUDED | Out of priority scope. Stale (11-30) and lineup-dependent |
| Corners, cards, correct score, HT/FT | EXCLUDED | Not in the brief's market list, mostly unlabelled or stale, and referee and lineups unknown |

---

## 1. Sunderland vs Liverpool

Premier League. Liverpool (home) v Sunderland (away). Kick-off 2026-12-02T19:30Z. ESPN 401879219. Feed DK prices given in the brief (-330 / +475 / +900): **re-verified, they match at 12:04Z.**

Sources: ODDS-401879219 (`https://sports.core.api.espn.com/v2/sports/soccer/leagues/eng.1/events/401879219/competitions/401879219/odds`), PROPS-401879219, SUM-401879219. DraftKings event id 35076438.

### Available outcomes: main markets (FACT, observed 2026-12-02T12:04Z)

| Market | Line | Period | Settlement | Outcome | Book | Decimal | Quoted as | Implied 1/odds | Observed (UTC) | Quote URL | Movement (DK open→current) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Liverpool | DraftKings | 1.30 | -330 | 0.769 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076438 | open 1.46 → 1.30 (shortened) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Draw | DraftKings | 5.75 | +475 | 0.174 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076438 | open 4.60 → 5.75 (drifted) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Sunderland | DraftKings | 10.00 | +900 | 0.100 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076438 | open 6.00 → 10.00 (drifted) |
| Handicap (DK "spread") | -1.5 | 90 min + stoppage | half-goal line: win/lose, no push | Liverpool | DraftKings | 1.80 | -125 | 0.556 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076438 | open 2.15 → 1.80 (shortened) |
| Handicap (DK "spread") | +1.5 | 90 min + stoppage | half-goal line: win/lose, no push | Sunderland | DraftKings | 1.90 | -110 | 0.526 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076438 | open 1.57 → 1.90 (drifted) |
| Total goals | 2.5 | 90 min + stoppage | half-goal line: win/lose, no push | Over 2.5 | DraftKings | 1.60 | -165 | 0.625 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076438 | unch. (open 1.60) |
| Total goals | 2.5 | 90 min + stoppage | half-goal line: win/lose, no push | Under 2.5 | DraftKings | 2.35 | +135 | 0.426 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076438 | open 2.25 → 2.35 (drifted) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Liverpool | bet365 | 1.286 | 2/7 | 0.778 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-420813868~2/7&bet=1 | not observed (single snapshot) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Draw | bet365 | 5.750 | 19/4 | 0.174 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-420813870~19/4&bet=1 | not observed (single snapshot) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Sunderland | bet365 | 9.500 | 17/2 | 0.105 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-420813871~17/2&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Liverpool or Draw | bet365 | 1.071 | 1/14 | 0.934 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421625091~1/14&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Draw or Sunderland | bet365 | 3.500 | 5/2 | 0.286 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421625075~5/2&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Liverpool or Sunderland | bet365 | 1.143 | 1/7 | 0.875 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421625088~1/7&bet=1 | not observed (single snapshot) |
| Goal line (Asian total) | 3 | 90 min + stoppage | whole line: push at exactly 3 goals (stake returned) | Over 3 | bet365 | 2.000 | 1/1 | 0.500 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331175-420813880~1/1&bet=1 | not observed (single snapshot) |
| Goal line (Asian total) | 3 | 90 min + stoppage | whole line: push at exactly 3 goals (stake returned) | Under 3 | bet365 | 1.850 | 17/20 | 0.541 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331175-420813881~17/20&bet=1 | not observed (single snapshot) |

### Margins and no-vig (DERIVED, not a forecast)

| Market | Overround | No-vig shares |
| --- | --- | --- |
| DraftKings 1X2 | 4.3% | Liverpool 0.737 / Draw 0.167 / Sunderland 0.096 |
| bet365 1X2 | 5.7% | Liverpool 0.736 / Draw 0.165 / Sunderland 0.100 |
| DraftKings total 2.5 | 5.1% | Over 0.595 / Under 0.405 |
| DraftKings handicap -1.5/+1.5 | 8.2% | Liverpool -1.5 0.514 / Sunderland +1.5 0.486 |
| bet365 goal line 3 | 4.1% | Over 0.481 / Under 0.519 (push/half outcomes ignored; approximate) |

Best observed 1X2 price per outcome (DERIVED): Liverpool: best 1.300 (DraftKings); Draw: best 5.750 (both); Sunderland: best 10.000 (DraftKings).

### Stale DraftKings prop copy: periods, double chance, margin (FACT, but STALE; re-verify before EV)

Source PROPS-401879219. These are one-sided "Yes" prices taken as listed. Double chance labels are inferred from the team tag (the untagged item is taken as home-or-away), cross-checked against bet365 DC.

| Market | Outcome | Period | Book | Decimal | American | Implied | DK open | Feed lastUpdated (UTC) | Quote URL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1st half 1X2 | Liverpool | 1st half | DraftKings | 1.66 | -150 | 0.602 | 1.86 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| 1st half 1X2 | Sunderland | 1st half | DraftKings | 8.50 | +750 | 0.118 | 5.25 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| 1st half 1X2 | Draw | 1st half | DraftKings | 2.55 | +155 | 0.392 | 2.45 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| 2nd half 1X2 | Liverpool | 2nd half | DraftKings | 1.54 | -185 | 0.649 | 1.74 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| 2nd half 1X2 | Sunderland | 2nd half | DraftKings | 7.00 | +600 | 0.143 | 5.00 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| 2nd half 1X2 | Draw | 2nd half | DraftKings | 3.05 | +205 | 0.328 | 2.75 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| Double chance | Liverpool or Draw (label inferred) | 90 min + stoppage | DraftKings | 1.06 | -1600 | 0.943 | 1.11 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| Double chance | Draw or Sunderland (label inferred) | 90 min + stoppage | DraftKings | 3.40 | +240 | 0.294 | 2.45 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| Double chance | Liverpool or Sunderland (label inferred) | 90 min + stoppage | DraftKings | 1.14 | -700 | 0.877 | 1.17 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| Win by 2+ | Liverpool | 90 min + stoppage | DraftKings | 1.80 | -125 | 0.556 | 2.15 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| Win by 2+ | Sunderland | 90 min + stoppage | DraftKings | 18.00 | +1700 | 0.056 | 11.00 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| Win both halves | Liverpool | 90 min + stoppage | DraftKings | 2.65 | +165 | 0.377 | 3.35 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |
| Win both halves | Sunderland | 90 min + stoppage | DraftKings | 51.00 | +5000 | 0.020 | 26.00 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076438 |

### Player props: anytime goalscorer (lineups NOT confirmed)

| Book | Player | Decimal | Quoted as | Implied | Time (UTC) | Movement | Quote URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bet365 | Alexander Isak | 2.050 | 21/20 | 0.488 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421637479~21/20&bet=1 |
| bet365 | Lewis Koumas | 2.200 | 6/5 | 0.455 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421637451~6/5&bet=1 |
| bet365 | Bradley Barcola | 2.500 | 6/4 | 0.400 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421637422~6/4&bet=1 |
| bet365 | Cody Gakpo | 2.500 | 6/4 | 0.400 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421637345~6/4&bet=1 |
| bet365 | Jayden Danns | 2.500 | 6/4 | 0.400 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421637538~6/4&bet=1 |
| bet365 | Federico Chiesa | 2.625 | 13/8 | 0.381 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331174-421637482~13/8&bet=1 |
| DraftKings | Alexander Isak | 1.71 | -140 | 0.585 | feed lastUpdated 2026-11-30T10:39Z (STALE) | open 1.71 | https://sportsbook.draftkings.com/event/35076438 |
| DraftKings | Lewis Koumas | 2.20 | +120 | 0.455 | feed lastUpdated 2026-11-30T10:39Z (STALE) | open 2.20 | https://sportsbook.draftkings.com/event/35076438 |
| DraftKings | Jayden Danns | 2.60 | +160 | 0.385 | feed lastUpdated 2026-11-30T10:39Z (STALE) | open 2.60 | https://sportsbook.draftkings.com/event/35076438 |
| DraftKings | Cody Gakpo | 3.10 | +210 | 0.323 | feed lastUpdated 2026-11-30T10:39Z (STALE) | open 3.10 | https://sportsbook.draftkings.com/event/35076438 |
| DraftKings | Víctor Muñoz | 3.25 | +225 | 0.308 | feed lastUpdated 2026-11-30T10:39Z (STALE) | open 3.25 | https://sportsbook.draftkings.com/event/35076438 |
| DraftKings | Bradley Barcola | 3.35 | +235 | 0.299 | feed lastUpdated 2026-11-30T10:39Z (STALE) | open 3.35 | https://sportsbook.draftkings.com/event/35076438 |

Settlement: the player must score in 90 minutes plus stoppage; own goals do not count. Whether a non-starter or non-participant is void depends on each book's rules, which were **not observed**.

### Movement and reading (facts vs inference)

- FACT: DraftKings has moved strongly toward Liverpool since open. Liverpool went 1.46 (-215) → 1.30 (-330), Sunderland drifted 6.00 → 10.00, and the draw drifted 4.60 → 5.75. Liverpool -1.5 shortened 2.15 → 1.80. Under 2.5 drifted 2.25 → 2.35, while Over 2.5 stayed at 1.60.
- FACT: the two books agree closely. bet365 has Liverpool 1.286, Draw 5.75 and Sunderland 9.50; no-vig Liverpool is 0.736 (bet365) v 0.737 (DK).
- DERIVED: the best observed prices are Liverpool 1.30 (DK), Draw 5.75 (both) and Sunderland 10.0 (DK). The DK handicap carries an 8.2% margin against 4.3% on DK 1X2, so the handicap is the more expensive market.
- DERIVED: the totals agree. DK Over 2.5 no-vig is 0.595. bet365's main Asian line is 3.0 (Over 2.00 / Under 1.85), the usual pairing for a market expecting about 3 goals.
- INFERENCE: the size of the open-to-current move (≈ 7 points of implied win probability) suggests news or heavy one-way money after opening. The feed does not show which. Stage 3 should check team news before trusting a price that has already moved this far.

### Uncertainty, flags and open questions

- UNKNOWN: why the line moved. DK's movement shows only open and current, with no times between.
- Data flag: both books list Lewis Koumas and Jayden Danns among the shortest Liverpool scorer prices. Squad and lineup are not confirmed, and goalscorer settlement rules for non-starters vary by book.
- Data flag: the DK prop copy prices Isak anytime at 1.71, against bet365 at 2.05. That gap is very large for the same outcome, and the DK prop data is 2 days old.
- UNKNOWN: DNB, Asian handicap 0/±0.25/±0.75/±1.0/±1.25, team totals and BTTS (side-labelled) prices were not observed.

### Hand-off to stage 3

- Use only the main-market rows above as observed prices. Re-quote anything marked STALE before computing EV.
- Settlement form: half lines use plain EV = p·odds − 1. Whole or quarter goal lines need the win/halfWin/push/halfLoss/loss split.
- This stage computes no p, EV or tier.

---
## 2. Nottingham Forest vs Hull City

Premier League. Hull City (home) v Nottingham Forest (away). Kick-off 2026-12-02T19:30Z. ESPN 401879220. Feed DK prices given in the brief (-105 / +300 / +250): **re-verified, they match at 12:04Z.**

Sources: ODDS-401879220 (`https://sports.core.api.espn.com/v2/sports/soccer/leagues/eng.1/events/401879220/competitions/401879220/odds`), PROPS-401879220, SUM-401879220. DraftKings event id 35076436.

### Available outcomes: main markets (FACT, observed 2026-12-02T12:04Z)

| Market | Line | Period | Settlement | Outcome | Book | Decimal | Quoted as | Implied 1/odds | Observed (UTC) | Quote URL | Movement (DK open→current) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Hull City | DraftKings | 4.00 | +300 | 0.250 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076436 | open 3.70 → 4.00 (drifted) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Draw | DraftKings | 3.50 | +250 | 0.286 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076436 | unch. (open 3.50) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Nottingham Forest | DraftKings | 1.95 | -105 | 0.513 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076436 | unch. (open 1.95) |
| Handicap (DK "spread") | +0.5 | 90 min + stoppage | half-goal line: win/lose, no push | Hull City | DraftKings | 1.83 | -120 | 0.546 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076436 | open 1.76 → 1.83 (drifted) |
| Handicap (DK "spread") | -0.5 | 90 min + stoppage | half-goal line: win/lose, no push | Nottingham Forest | DraftKings | 1.86 | -115 | 0.538 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076436 | open 1.83 → 1.86 (drifted) |
| Total goals | 2.5 | 90 min + stoppage | half-goal line: win/lose, no push | Over 2.5 | DraftKings | 2.05 | +105 | 0.488 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076436 | open 1.86 → 2.05 (drifted) |
| Total goals | 2.5 | 90 min + stoppage | half-goal line: win/lose, no push | Under 2.5 | DraftKings | 1.80 | -125 | 0.556 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076436 | open 1.83 → 1.80 (shortened) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Hull City | bet365 | 4.100 | 31/10 | 0.244 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-420813548~31/10&bet=1 | not observed (single snapshot) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Draw | bet365 | 3.400 | 12/5 | 0.294 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-420813556~12/5&bet=1 | not observed (single snapshot) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Nottingham Forest | bet365 | 1.950 | 19/20 | 0.513 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-420813558~19/20&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Hull City or Draw | bet365 | 1.800 | 4/5 | 0.556 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421583628~4/5&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Draw or Nottingham Forest | bet365 | 1.222 | 2/9 | 0.818 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421583611~2/9&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Hull City or Nottingham Forest | bet365 | 1.300 | 3/10 | 0.769 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421583619~3/10&bet=1 | not observed (single snapshot) |
| Goal line (Asian total) | 2.25 | 90 min + stoppage | quarter line 2.25 = half stake on 2.0, half on 2.5: Over loses half at exactly 2, Under wins half at exactly 2 | Over 2.25 | bet365 | 1.800 | 4/5 | 0.556 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331173-420813576~4/5&bet=1 | not observed (single snapshot) |
| Goal line (Asian total) | 2.25 | 90 min + stoppage | quarter line 2.25 = half stake on 2.0, half on 2.5: Over loses half at exactly 2, Under wins half at exactly 2 | Under 2.25 | bet365 | 2.050 | 21/20 | 0.488 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331173-420813582~21/20&bet=1 | not observed (single snapshot) |

### Margins and no-vig (DERIVED, not a forecast)

| Market | Overround | No-vig shares |
| --- | --- | --- |
| DraftKings 1X2 | 4.9% | Hull City 0.238 / Draw 0.272 / Nottingham Forest 0.489 |
| bet365 1X2 | 5.1% | Hull City 0.232 / Draw 0.280 / Nottingham Forest 0.488 |
| DraftKings total 2.5 | 4.3% | Over 0.468 / Under 0.532 |
| DraftKings handicap +0.5/-0.5 | 8.4% | Hull City +0.5 0.504 / Nottingham Forest -0.5 0.496 |
| bet365 goal line 2.25 | 4.3% | Over 0.532 / Under 0.468 (push/half outcomes ignored; approximate) |

Best observed 1X2 price per outcome (DERIVED): Hull City: best 4.100 (bet365); Draw: best 3.500 (DraftKings); Nottingham Forest: best 1.950 (both).

### Stale DraftKings prop copy: periods, double chance, margin (FACT, but STALE; re-verify before EV)

Source PROPS-401879220. These are one-sided "Yes" prices taken as listed. Double chance labels are inferred from the team tag (the untagged item is taken as home-or-away), cross-checked against bet365 DC.

| Market | Outcome | Period | Book | Decimal | American | Implied | DK open | Feed lastUpdated (UTC) | Quote URL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1st half 1X2 | Hull City | 1st half | DraftKings | 4.30 | +330 | 0.233 | 3.85 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| 1st half 1X2 | Nottingham Forest | 1st half | DraftKings | 2.50 | +150 | 0.400 | 2.50 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| 1st half 1X2 | Draw | 1st half | DraftKings | 2.10 | +110 | 0.476 | 2.15 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| 2nd half 1X2 | Hull City | 2nd half | DraftKings | 3.95 | +295 | 0.253 | 3.65 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| 2nd half 1X2 | Nottingham Forest | 2nd half | DraftKings | 2.30 | +130 | 0.435 | 2.25 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| 2nd half 1X2 | Draw | 2nd half | DraftKings | 2.30 | +130 | 0.435 | 2.35 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| Double chance | Hull City or Draw (label inferred) | 90 min + stoppage | DraftKings | 1.83 | -120 | 0.546 | 1.76 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| Double chance | Draw or Nottingham Forest (label inferred) | 90 min + stoppage | DraftKings | 1.25 | -400 | 0.800 | 1.25 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| Double chance | Hull City or Nottingham Forest (label inferred) | 90 min + stoppage | DraftKings | 1.31 | -320 | 0.763 | 1.27 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| Win by 2+ | Hull City | 90 min + stoppage | DraftKings | 8.50 | +750 | 0.118 | 7.50 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| Win by 2+ | Nottingham Forest | 90 min + stoppage | DraftKings | 3.70 | +270 | 0.270 | 3.55 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| Win both halves | Hull City | 90 min + stoppage | DraftKings | 16.00 | +1500 | 0.062 | 15.00 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |
| Win both halves | Nottingham Forest | 90 min + stoppage | DraftKings | 6.00 | +500 | 0.167 | 5.75 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076436 |

### Player props: anytime goalscorer (lineups NOT confirmed)

| Book | Player | Decimal | Quoted as | Implied | Time (UTC) | Movement | Quote URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bet365 | Chris Wood | 2.750 | 7/4 | 0.364 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421615313~7/4&bet=1 |
| bet365 | Arnaud Kalimuendo | 3.000 | 2/1 | 0.333 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421615307~2/1&bet=1 |
| bet365 | Igor Jesus | 3.000 | 2/1 | 0.333 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421615439~2/1&bet=1 |
| bet365 | Liam Delap | 3.000 | 2/1 | 0.333 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421615404~2/1&bet=1 |
| bet365 | Oliver McBurnie | 3.600 | 13/5 | 0.278 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421615392~13/5&bet=1 |
| bet365 | Joe Gelhardt | 3.750 | 11/4 | 0.267 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331172-421615293~11/4&bet=1 |
| DraftKings | Liam Delap | 2.90 | +190 | 0.345 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 2.80 | https://sportsbook.draftkings.com/event/35076436 |
| DraftKings | Chris Wood | 3.20 | +220 | 0.312 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 3.10 | https://sportsbook.draftkings.com/event/35076436 |
| DraftKings | Arnaud Kalimuendo | 3.30 | +230 | 0.303 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 3.20 | https://sportsbook.draftkings.com/event/35076436 |
| DraftKings | Morgan Gibbs-White | 3.40 | +240 | 0.294 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 3.30 | https://sportsbook.draftkings.com/event/35076436 |
| DraftKings | Oliver McBurnie | 3.45 | +245 | 0.290 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 3.20 | https://sportsbook.draftkings.com/event/35076436 |
| DraftKings | Dan Ndoye | 3.80 | +280 | 0.263 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 3.70 | https://sportsbook.draftkings.com/event/35076436 |

Settlement: the player must score in 90 minutes plus stoppage; own goals do not count. Whether a non-starter or non-participant is void depends on each book's rules, which were **not observed**.

### Movement and reading (facts vs inference)

- FACT: DK Forest is unchanged at 1.95, Hull drifted 3.70 → 4.00 and the draw is unchanged at 3.50. Over 2.5 drifted 1.86 → 2.05 and Under 2.5 shortened 1.83 → 1.80.
- FACT: bet365 has Hull 4.10, Draw 3.40, Forest 1.95. Its Asian goal line is **2.25**: Over 1.80, Under 2.05.
- DERIVED: the best observed prices are Hull 4.10 (bet365), Draw 3.50 (DK) and Forest 1.95 (both).
- DERIVED, same-outcome pricing:
  - "Hull +0.5" at DK 1.83 settles exactly like "Hull or Draw", which is 1.80 at bet365, so **DK +0.5 is the better price** for that outcome.
  - "Forest -0.5" at DK 1.86 settles exactly like a Forest win, where the moneyline pays 1.95, so **the 1X2 price is better**.
- INFERENCE: the totals market has moved toward fewer goals. DK's Over 2.5 drifted, and bet365 hangs its main line at 2.25 rather than 2.5, which implies a lower-scoring expectation than event 1.

### Uncertainty, flags and open questions

- Settlement flag: the bet365 goal line 2.25 is a quarter line. Over 2.25 **loses half** at exactly 2 goals and Under 2.25 **wins half** at exactly 2 goals. Stage 3 must split outcomes accordingly.
- Data flag: the scorer lists differ between books. DK's shortest is Delap 2.90 (stale, 11-30); bet365's is Wood 2.75. Delap appears in both, which supports that he is a squad member. Lineups are unconfirmed.
- UNKNOWN: DNB, other Asian handicap lines, and side-labelled team totals and BTTS were not observed.

### Hand-off to stage 3

- Use only the main-market rows above as observed prices. Re-quote anything marked STALE before computing EV.
- Settlement form: half lines use plain EV = p·odds − 1. Whole or quarter goal lines need the win/halfWin/push/halfLoss/loss split.
- This stage computes no p, EV or tier.

---
## 3. Crystal Palace vs Chelsea

Premier League. Chelsea (home) v Crystal Palace (away). Kick-off 2026-12-02T19:30Z. ESPN 401879222. Feed DK prices given in the brief (-155 / +330 / +380): **re-verified, they match at 12:04Z.**

Sources: ODDS-401879222 (`https://sports.core.api.espn.com/v2/sports/soccer/leagues/eng.1/events/401879222/competitions/401879222/odds`), PROPS-401879222, SUM-401879222. DraftKings event id 35076437.

### Available outcomes: main markets (FACT, observed 2026-12-02T12:04Z)

| Market | Line | Period | Settlement | Outcome | Book | Decimal | Quoted as | Implied 1/odds | Observed (UTC) | Quote URL | Movement (DK open→current) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Chelsea | DraftKings | 1.64 | -155 | 0.610 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076437 | open 1.62 → 1.64 (drifted) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Draw | DraftKings | 4.30 | +330 | 0.233 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076437 | unch. (open 4.30) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Crystal Palace | DraftKings | 4.80 | +380 | 0.208 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076437 | open 4.50 → 4.80 (drifted) |
| Handicap (DK "spread") | -0.5 | 90 min + stoppage | half-goal line: win/lose, no push | Chelsea | DraftKings | 1.58 | -170 | 0.633 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076437 | open 1.55 → 1.58 (drifted) |
| Handicap (DK "spread") | +0.5 | 90 min + stoppage | half-goal line: win/lose, no push | Crystal Palace | DraftKings | 2.25 | +125 | 0.444 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076437 | open 2.15 → 2.25 (drifted) |
| Total goals | 3.5 | 90 min + stoppage | half-goal line: win/lose, no push | Over 3.5 | DraftKings | 2.30 | +130 | 0.435 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076437 | open 2.20 → 2.30 (drifted) |
| Total goals | 3.5 | 90 min + stoppage | half-goal line: win/lose, no push | Under 3.5 | DraftKings | 1.60 | -165 | 0.625 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35076437 | unch. (open 1.60) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Chelsea | bet365 | 1.615 | 8/13 | 0.619 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-420812965~8/13&bet=1 | not observed (single snapshot) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Draw | bet365 | 4.333 | 10/3 | 0.231 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-420812971~10/3&bet=1 | not observed (single snapshot) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Crystal Palace | bet365 | 4.750 | 15/4 | 0.211 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-420812973~15/4&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Chelsea or Draw | bet365 | 1.182 | 2/11 | 0.846 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421535904~2/11&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Draw or Crystal Palace | bet365 | 2.250 | 5/4 | 0.444 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421535886~5/4&bet=1 | not observed (single snapshot) |
| Double chance | — | 90 min + stoppage | win/lose, no push | Chelsea or Crystal Palace | bet365 | 1.200 | 1/5 | 0.833 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421535901~1/5&bet=1 | not observed (single snapshot) |
| Goal line (Asian total) | 3 | 90 min + stoppage | whole line: push at exactly 3 goals (stake returned) | Over 3 | bet365 | 1.875 | 7/8 | 0.533 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331167-420812996~7/8&bet=1 | not observed (single snapshot) |
| Goal line (Asian total) | 3 | 90 min + stoppage | whole line: push at exactly 3 goals (stake returned) | Under 3 | bet365 | 1.975 | 39/40 | 0.506 | 2026-12-02T12:04Z | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331167-420813000~39/40&bet=1 | not observed (single snapshot) |

### Margins and no-vig (DERIVED, not a forecast)

| Market | Overround | No-vig shares |
| --- | --- | --- |
| DraftKings 1X2 | 5.1% | Chelsea 0.580 / Draw 0.221 / Crystal Palace 0.198 |
| bet365 1X2 | 6.1% | Chelsea 0.584 / Draw 0.218 / Crystal Palace 0.199 |
| DraftKings total 3.5 | 6.0% | Over 0.410 / Under 0.590 |
| DraftKings handicap -0.5/+0.5 | 7.7% | Chelsea -0.5 0.587 / Crystal Palace +0.5 0.413 |
| bet365 goal line 3 | 4.0% | Over 0.513 / Under 0.487 (push/half outcomes ignored; approximate) |

Best observed 1X2 price per outcome (DERIVED): Chelsea: best 1.640 (DraftKings); Draw: best 4.333 (bet365); Crystal Palace: best 4.800 (DraftKings).

### Stale DraftKings prop copy: periods, double chance, margin (FACT, but STALE; re-verify before EV)

Source PROPS-401879222. These are one-sided "Yes" prices taken as listed. Double chance labels are inferred from the team tag (the untagged item is taken as home-or-away), cross-checked against bet365 DC.

| Market | Outcome | Period | Book | Decimal | American | Implied | DK open | Feed lastUpdated (UTC) | Quote URL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1st half 1X2 | Chelsea | 1st half | DraftKings | 2.05 | +105 | 0.488 | 2.00 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| 1st half 1X2 | Crystal Palace | 1st half | DraftKings | 4.60 | +360 | 0.217 | 4.50 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| 1st half 1X2 | Draw | 1st half | DraftKings | 2.45 | +145 | 0.408 | 2.45 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| 2nd half 1X2 | Chelsea | 2nd half | DraftKings | 1.90 | -110 | 0.526 | 1.86 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| 2nd half 1X2 | Crystal Palace | 2nd half | DraftKings | 4.30 | +330 | 0.233 | 4.10 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| 2nd half 1X2 | Draw | 2nd half | DraftKings | 2.80 | +180 | 0.357 | 2.70 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| Double chance | Chelsea or Draw (label inferred) | 90 min + stoppage | DraftKings | 1.19 | -525 | 0.840 | 1.18 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| Double chance | Draw or Crystal Palace (label inferred) | 90 min + stoppage | DraftKings | 2.20 | +120 | 0.455 | 2.10 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| Double chance | Chelsea or Crystal Palace (label inferred) | 90 min + stoppage | DraftKings | 1.22 | -450 | 0.820 | 1.20 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| Win by 2+ | Chelsea | 90 min + stoppage | DraftKings | 2.60 | +160 | 0.385 | 2.45 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| Win by 2+ | Crystal Palace | 90 min + stoppage | DraftKings | 9.50 | +850 | 0.105 | 8.50 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| Win both halves | Chelsea | 90 min + stoppage | DraftKings | 4.00 | +300 | 0.250 | 3.95 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |
| Win both halves | Crystal Palace | 90 min + stoppage | DraftKings | 19.00 | +1800 | 0.053 | 19.00 | 2026-11-23T14:15Z | https://sportsbook.draftkings.com/event/35076437 |

### Player props: anytime goalscorer (lineups NOT confirmed)

| Book | Player | Decimal | Quoted as | Implied | Time (UTC) | Movement | Quote URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bet365 | Joao Pedro | 1.952 | 20/21 | 0.512 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421570442~20/21&bet=1 |
| bet365 | Cole Palmer | 2.100 | 11/10 | 0.476 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421570532~11/10&bet=1 |
| bet365 | Danny Welbeck | 2.100 | 11/10 | 0.476 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421570472~11/10&bet=1 |
| bet365 | Emanuel Emegha | 2.250 | 5/4 | 0.444 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421570539~5/4&bet=1 |
| bet365 | Estevao | 2.625 | 13/8 | 0.381 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421570534~13/8&bet=1 |
| bet365 | Morgan Rogers | 2.625 | 13/8 | 0.381 | 2026-12-02T12:04Z (snapshot) | not observed | https://www.bet365.com/dl/sportsbookredirect?affiliate=365_728984&bs=204331165-421570447~13/8&bet=1 |
| DraftKings | Danny Welbeck | 2.35 | +135 | 0.426 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 2.35 | https://sportsbook.draftkings.com/event/35076437 |
| DraftKings | Morgan Rogers | 2.60 | +160 | 0.385 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 2.60 | https://sportsbook.draftkings.com/event/35076437 |
| DraftKings | Jean-Philippe Mateta | 2.90 | +190 | 0.345 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 2.95 | https://sportsbook.draftkings.com/event/35076437 |
| DraftKings | Cole Palmer | 2.90 | +190 | 0.345 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 2.85 | https://sportsbook.draftkings.com/event/35076437 |
| DraftKings | Pedro Neto | 3.40 | +240 | 0.294 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 3.35 | https://sportsbook.draftkings.com/event/35076437 |
| DraftKings | Eddie Nketiah | 3.50 | +250 | 0.286 | feed lastUpdated 2026-11-30T11:03Z (STALE) | open 3.55 | https://sportsbook.draftkings.com/event/35076437 |

Settlement: the player must score in 90 minutes plus stoppage; own goals do not count. Whether a non-starter or non-participant is void depends on each book's rules, which were **not observed**.

### Movement and reading (facts vs inference)

- FACT: DK has small drifts on both sides. Chelsea went 1.62 → 1.64 and Palace 4.50 → 4.80, with the draw unchanged at 4.30. The DK main total is **3.5**; Over drifted 2.20 → 2.30 while Under held at 1.60.
- FACT: bet365 has Chelsea 1.615, Draw 4.333, Palace 4.75. Its Asian goal line is **3.0**: Over 1.875, Under 1.975.
- DERIVED: the best observed prices are Chelsea 1.64 (DK), Draw 4.333 (bet365) and Palace 4.80 (DK).
- DERIVED, same-outcome pricing:
  - "Chelsea -0.5" at DK 1.58 equals a Chelsea win, which pays 1.64 on the moneyline, so the **1X2 price is better**.
  - "Palace +0.5" at DK 2.25 equals "Draw or Palace", which is also 2.25 at bet365, so the two prices are equal.
- INFERENCE: the books hang their main totals at different lines (DK 3.5, bet365 3.0). Read together they point to an expectation near 3 goals: the DK Under 3.5 no-vig is 0.59 and the bet365 line 3.0 sits close to an even split.

### Uncertainty, flags and open questions

- Data flag: the scorer lists **conflict** between books. DK (stale, 11-30) lists Morgan Rogers, Mateta, Nketiah and Quenda. bet365 lists Joao Pedro, Emegha and Estevao. Only Welbeck and Palmer appear in both. I cannot tell from these sources which squad lists are current. Treat any player prop here as unverified.
- Settlement flag: the bet365 3.0 line pushes at exactly 3 goals.
- UNKNOWN: DNB, other Asian handicap lines, and side-labelled team totals and BTTS were not observed.

### Hand-off to stage 3

- Use only the main-market rows above as observed prices. Re-quote anything marked STALE before computing EV.
- Settlement form: half lines use plain EV = p·odds − 1. Whole or quarter goal lines need the win/halfWin/push/halfLoss/loss split.
- This stage computes no p, EV or tier.

---
## 4. Real Madrid vs Real Sociedad

LaLiga. Real Sociedad (home) v Real Madrid (away). Kick-off 2026-12-02T18:00Z. ESPN 401882698. Feed DK prices given in the brief (-235 / +500 / +450): **re-verified, they match at 12:04Z.**

Sources: ODDS-401882698 (`https://sports.core.api.espn.com/v2/sports/soccer/leagues/esp.1/events/401882698/competitions/401882698/odds`), PROPS-401882698, SUM-401882698. DraftKings event id 35092101.

### Available outcomes: main markets (FACT, observed 2026-12-02T12:04Z)

| Market | Line | Period | Settlement | Outcome | Book | Decimal | Quoted as | Implied 1/odds | Observed (UTC) | Quote URL | Movement (DK open→current) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Real Sociedad | DraftKings | 6.00 | +500 | 0.167 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35092101 | unch. (open 6.00) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Draw | DraftKings | 5.50 | +450 | 0.182 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35092101 | open 5.00 → 5.50 (drifted) |
| 1X2 (winner) | — | 90 min + stoppage | win/lose, no push | Real Madrid | DraftKings | 1.42 | -235 | 0.704 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35092101 | open 1.43 → 1.42 (shortened) |
| Handicap (DK "spread") | +1.5 | 90 min + stoppage | half-goal line: win/lose, no push | Real Sociedad | DraftKings | 1.71 | -140 | 0.585 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35092101 | open 1.68 → 1.71 (drifted) |
| Handicap (DK "spread") | -1.5 | 90 min + stoppage | half-goal line: win/lose, no push | Real Madrid | DraftKings | 2.00 | +100 | 0.500 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35092101 | unch. (open 2.00) |
| Total goals | 3.5 | 90 min + stoppage | half-goal line: win/lose, no push | Over 3.5 | DraftKings | 1.76 | -130 | 0.568 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35092101 | unch. (open 1.76) |
| Total goals | 3.5 | 90 min + stoppage | half-goal line: win/lose, no push | Under 3.5 | DraftKings | 2.05 | +105 | 0.488 | 2026-12-02T12:04Z | https://sportsbook.draftkings.com/event/35092101 | open 2.00 → 2.05 (drifted) |

### Margins and no-vig (DERIVED, not a forecast)

| Market | Overround | No-vig shares |
| --- | --- | --- |
| DraftKings 1X2 | 5.3% | Real Sociedad 0.158 / Draw 0.173 / Real Madrid 0.669 |
| DraftKings total 3.5 | 5.6% | Over 0.538 / Under 0.462 |
| DraftKings handicap +1.5/-1.5 | 8.5% | Real Sociedad +1.5 0.539 / Real Madrid -1.5 0.461 |

### Stale DraftKings prop copy: periods, double chance, margin (FACT, but STALE; re-verify before EV)

Source PROPS-401882698. These are one-sided "Yes" prices taken as listed. Double chance labels are inferred from the team tag (the untagged item is taken as home-or-away). There is **no bet365 cross-check** for this event.

| Market | Outcome | Period | Book | Decimal | American | Implied | DK open | Feed lastUpdated (UTC) | Quote URL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1st half 1X2 | Real Madrid | 1st half | DraftKings | 1.76 | -130 | 0.568 | 1.80 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| 1st half 1X2 | Real Sociedad | 1st half | DraftKings | 4.90 | +390 | 0.204 | 4.80 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| 1st half 1X2 | Draw | 1st half | DraftKings | 2.95 | +195 | 0.339 | 2.85 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| 2nd half 1X2 | Real Madrid | 2nd half | DraftKings | 1.66 | -150 | 0.602 | 1.66 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| 2nd half 1X2 | Real Sociedad | 2nd half | DraftKings | 4.90 | +390 | 0.204 | 4.70 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| 2nd half 1X2 | Draw | 2nd half | DraftKings | 3.20 | +220 | 0.312 | 3.15 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| Double chance | Draw or Real Madrid (label inferred) | 90 min + stoppage | DraftKings | 1.13 | -750 | 0.885 | 1.12 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| Double chance | Real Sociedad or Draw (label inferred) | 90 min + stoppage | DraftKings | 2.75 | +175 | 0.364 | 2.65 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| Double chance | Real Sociedad or Real Madrid (label inferred) | 90 min + stoppage | DraftKings | 1.15 | -650 | 0.870 | 1.15 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| Win by 2+ | Real Madrid | 90 min + stoppage | DraftKings | 2.00 | +100 | 0.500 | 2.00 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| Win by 2+ | Real Sociedad | 90 min + stoppage | DraftKings | 11.00 | +1000 | 0.091 | 10.50 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| Win both halves | Real Madrid | 90 min + stoppage | DraftKings | 3.00 | +200 | 0.333 | 3.05 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |
| Win both halves | Real Sociedad | 90 min + stoppage | DraftKings | 23.00 | +2200 | 0.043 | 21.00 | 2026-11-26T12:04Z | https://sportsbook.draftkings.com/event/35092101 |

### Player props: anytime goalscorer (lineups NOT confirmed)

| Book | Player | Decimal | Quoted as | Implied | Time (UTC) | Movement | Quote URL |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DraftKings | Jude Bellingham | 2.85 | +185 | 0.351 | feed lastUpdated 2026-11-30T17:04Z (STALE) | open 2.95 | https://sportsbook.draftkings.com/event/35092101 |
| DraftKings | Yan Diomande | 3.20 | +220 | 0.312 | feed lastUpdated 2026-11-30T17:04Z (STALE) | open 3.30 | https://sportsbook.draftkings.com/event/35092101 |
| DraftKings | Mikel Oyarzabal | 3.70 | +270 | 0.270 | feed lastUpdated 2026-11-30T17:04Z (STALE) | open 3.65 | https://sportsbook.draftkings.com/event/35092101 |
| DraftKings | Luka Sucic | 3.80 | +280 | 0.263 | feed lastUpdated 2026-11-30T17:04Z (STALE) | open 3.75 | https://sportsbook.draftkings.com/event/35092101 |
| DraftKings | Gorka Carrera | 4.50 | +350 | 0.222 | feed lastUpdated 2026-11-30T17:04Z (STALE) | open 4.50 | https://sportsbook.draftkings.com/event/35092101 |
| DraftKings | Gonçalo Guedes | 4.70 | +370 | 0.213 | feed lastUpdated 2026-11-30T17:04Z (STALE) | open 4.60 | https://sportsbook.draftkings.com/event/35092101 |

Settlement: the player must score in 90 minutes plus stoppage; own goals do not count. Whether a non-starter or non-participant is void depends on each book's rules, which were **not observed**.

### Movement and reading (facts vs inference)

- FACT: DK has Real Madrid 1.43 → 1.42, Real Sociedad unchanged at 6.00 and the draw drifted 5.00 → 5.50. The DK main total is **3.5**, with Over 1.76 unchanged and Under 2.00 → 2.05. Real Madrid -1.5 is unchanged at 2.00; Real Sociedad +1.5 went 1.68 → 1.71.
- FACT: **bet365 is not observed for this event.** ESPN's odds feed returned DraftKings only (count = 1).
- DERIVED: DK 1X2 no-vig is Real Madrid 0.669, Draw 0.173, Real Sociedad 0.158. Over 3.5 no-vig is 0.538, the highest-scoring expectation of the four events.
- INFERENCE: the market is steady, with the draw drifting slightly. There is only one book, so there is no cross-book check on these prices.

### Uncertainty, flags and open questions

- Single-source risk: every price for this event comes from DraftKings via ESPN, with no second book to confirm it.
- Data flag: the DK scorer list (stale, 11-30) has Bellingham 2.85 and Diomande 3.20 as the shortest. Lineups are unconfirmed.
- UNKNOWN: bet365 or any other book, the Asian goal line, DNB, and side-labelled team totals and BTTS were not observed.

### Hand-off to stage 3

- Use only the main-market rows above as observed prices. Re-quote anything marked STALE before computing EV.
- Settlement form: half lines use plain EV = p·odds − 1. Whole or quarter goal lines need the win/halfWin/push/halfLoss/loss split.
- This stage computes no p, EV or tier.

---
## Agent

- **Stage that ran:** Stage 2 of 3, markets specialist, in its own seat. I opened the stage-1 file's header only to confirm the repository layout and used none of its content. Stage 3 (risk reviewer) **has not run**. No probability, EV, tier or pick appears in this file.
- **Model:** Claude Opus 5.5 (`claude-opus-5-5`), a single agent. No other agents or tools ran besides HTTP fetches of the sources listed and local Python arithmetic.
- **Findings:**
  - Main-market prices were re-verified for all 4 events, and the brief's DK feed prices match at 12:04Z.
  - Event 1 shows the largest movement: Liverpool shortened from 1.46 to 1.30.
  - Event 2's quarter goal line (2.25) and events 1 and 3's whole lines (3.0) need split settlement.
  - Event 4 has a single book only.
  - Same-outcome price differences are noted in events 2 and 3. DK ±0.5 lines are not always as good as 1X2 or DC.
- **Disagreements and conflicts found:**
  - The books' goalscorer lists conflict for Chelsea v Palace.
  - The DK prop copy is stale and sometimes far from bet365 (Isak 1.71 v 2.05).
  - DK and bet365 hang their main totals on different lines (3.5 v 3.0) for event 3.
- **Gaps:**
  - Only two books were visible (DK and bet365), and bet365 was absent for event 4.
  - There is no sharp or exchange reference (no Pinnacle or Betfair).
  - DraftKings' own API returned 403 and was not bypassed.
  - Movement is open v current only, with no intermediate times.
  - bet365 has no open price and no timestamp.
  - Prop timestamps are inconsistent (some later than retrieval).
  - DNB, alternate Asian handicaps, side-labelled team totals and BTTS were not observed.
  - Lineups are unconfirmed, which affects every player prop.
- **Validity:** prices move. Every price here is as of about 2026-12-02T12:04Z and must be re-quoted before kick-off. Nothing here guarantees any outcome or profit.
