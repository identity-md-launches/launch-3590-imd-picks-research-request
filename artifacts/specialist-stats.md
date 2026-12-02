# IMD PICKS — Stage 1 of 3: Stats Specialist Report

Request: 4 events, 2026-12-02 (times in UTC). This stage covers **stats, history, form, H2H, matchups, injuries/lineups and schedule only**. It contains no prices, odds or EV. Pricing is stage 2 and probability/EV is stage 3.

## Sources and retrieval times

All numbered facts come from ESPN's public site API (the same data that backs espn.com match pages). Each fact below names the source key:

| Key | URL | Retrieved (UTC) |
|---|---|---|
| S-219 | https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879219 (page: https://www.espn.com/soccer/match/_/gameId/401879219) | 2026-12-02T12:00Z |
| S-220 | https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879220 (page: https://www.espn.com/soccer/match/_/gameId/401879220) | 2026-12-02T12:00Z |
| S-222 | https://site.api.espn.com/apis/site/v2/sports/soccer/eng.1/summary?event=401879222 (page: https://www.espn.com/soccer/match/_/gameId/401879222) | 2026-12-02T12:00Z |
| S-698 | https://site.api.espn.com/apis/site/v2/sports/soccer/esp.1/summary?event=401882698 (page: https://www.espn.com/soccer/match/_/gameId/401882698) | 2026-12-02T12:00Z |
| R-{id} | Completed league results: https://site.api.espn.com/apis/site/v2/sports/soccer/{league}/teams/{id}/schedule | 2026-12-02T12:01Z |
| F-{id} | Upcoming fixtures, all competitions: https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/{id}/schedule?fixture=true | 2026-12-02T12:01Z |
| I-{id} | Injuries: https://site.api.espn.com/apis/site/v2/sports/soccer/{league}/teams/{id}/injuries. **Returned `{}` (empty) for all 8 teams.** | 2026-12-02T12:01Z |

ESPN team IDs: Liverpool 364, Sunderland 366, Hull City 306, Nottingham Forest 393, Chelsea 363, Crystal Palace 384 (eng.1), Real Sociedad 89, Real Madrid 86 (esp.1).

How to read the labels:
- **FACT** means taken directly from a source above.
- **DERIVED** means computed by me from FACT rows: counts, per-game rates and home/away splits from the R-{id} result lists.
- **INFERENCE** means my analytical judgement. It is not a probability for pricing; the stage-3 risk reviewer must set those.
- **UNKNOWN** means not found or not verifiable from a reliable current source.

Across all events: **No confirmed lineups, injury lists or xG/xGA data could be obtained.** ESPN's rosters were empty (pre-match) and its injuries endpoint was empty. Web searches at about 12:02Z for current team news returned only articles from previous seasons, which I discarded as unreliable for these fixtures. Every lineup or availability point below is therefore UNKNOWN, and stage 3 should treat that as a material risk.

---

## 1. Sunderland vs Liverpool

Premier League. Liverpool (home) v Sunderland (away). Kick-off 2026-12-02T19:30Z, Anfield [S-219].

**Table and season (FACT, S-219)**
- Liverpool: 4th, P12 6-4-2, 22 pts, GF 19, GA 11, GD +8.
- Sunderland: 18th, P12 2-3-7, 9 pts, GF 8, GA 19, GD -11.

**Home/away splits, league (DERIVED, R-364 / R-366)**

| | n | W-D-L | GF/g | GA/g | O2.5 | BTTS | CS | Failed to score |
|---|---|---|---|---|---|---|---|---|
| Liverpool home | 6 | 2-2-2 | 1.33 | 1.00 | 3/6 | 1/6 | 3/6 | 3/6 |
| Liverpool away | 6 | 4-2-0 | 1.83 | 0.83 | 3/6 | 4/6 | 2/6 | 0/6 |
| Sunderland away | 6 | 0-2-4 | 1.00 | 2.17 | 3/6 | 4/6 | 1/6 | 2/6 |
| Sunderland home | 6 | 2-1-3 | 0.33 | 1.00 | 0/6 | 0/6 | 3/6 | 4/6 |

- Liverpool's home league results (FACT, R-364): Man Utd 4-0, Arsenal 0-1, Brighton 2-0, Man City 0-3, Fulham 0-0, Nott'm Forest 2-2. They failed to score in 3 of 6 home games.
- Sunderland's away league results (FACT, R-366): Aston Villa 0-0, Coventry 1-3, Bournemouth 0-2, Man City 3-5, Brentford 1-1, Ipswich 1-2.

**Recent form, all competitions, last 5 (FACT, S-219)**
- Liverpool: L 2-3 at Fenerbahçe (UCL, 11-04), W 3-1 at Palace (11-08), W 4-0 v Man Utd (11-22), W 3-0 at Club Brugge (UCL, 11-25), D 1-1 at Everton (11-29).
- Sunderland: L 0-2 v Dinamo Zagreb (UEL, 11-05), W 1-0 v Chelsea (11-08), D 0-0 at Aston Villa (11-21), D 1-1 v Jagiellonia (UEL, 11-26), L 0-2 v Tottenham (11-29).

**H2H (FACT, S-219 season series, "LIV leads 3-0-2")**
- Liverpool 4-2 Sunderland (2026-07-25; looks like a pre-season fixture by date, competition not stated).
- Sunderland 0-1 Liverpool (2026-02-11).
- Liverpool 1-1 Sunderland (2025-12-03).
- Sunderland 2-2 Liverpool (2017-01-02).
- Liverpool 2-0 Sunderland (2016-11-26).

**Key players, season (FACT, S-219 leaders)**
- Liverpool: Isak 7 goals in 11 matches and 34 shots; Víctor Muñoz 3 goals; Wirtz 5 assists and 29 shots; Barcola 4 assists; Alisson 32 saves.
- Sunderland: Le Fée 3 goals and 20 shots; Brobbey 3 goals in 8 matches; Roefs 30 saves.

**Schedule and congestion (FACT, S-219 / F-364 / F-366)**
- Liverpool: played 11-29 (Everton). Next: 12-05 at Chelsea (EPL), 12-09 v Porto (UCL).
- Sunderland: played 11-29. Next: 12-06 at Newcastle (Tyne–Wear derby), 12-10 at AC Milan (UEL).
- Both sides are on 3 days' rest. Both have a big fixture on the weekend.

**Injuries and lineups:** UNKNOWN (I-364 and I-366 empty; no current team news found). An ESPN headline dated 2026-12-02T10:16Z reports Bayern interest in Liverpool winger Rio Ngumoha (https://www.espn.com/soccer/story/_/id/50661558/transfer-rumors-news-bayern-munich-liverpool-rio-ngumoha). This is transfer news, not an availability fact.

**Inferences**
- INFERENCE: The quality and table gap clearly favours Liverpool. However, Liverpool's home attack has been inconsistent: they blanked in 3 of 6 home league games, two of them against top sides (Arsenal and Man City) and one against Fulham. Sunderland's attack is the league's weakest (0.67 GF/g).
- INFERENCE: Props on Liverpool winning to nil or Sunderland not scoring have stronger supporting evidence than high totals. Sunderland have failed to score in 6/12 league games, and Liverpool kept 3/6 clean sheets at home.
- INFERENCE: The Chelsea away game on 12-05 creates rotation risk for Liverpool. That risk cannot be quantified without a lineup.
- UNKNOWN: xG/xGA, pressing and set-piece data; confirmed XIs.

---

## 2. Nottingham Forest vs Hull City

Premier League. Hull City (home) v Nottingham Forest (away). Kick-off 2026-12-02T19:30Z, The MKM Stadium [S-220].

**Table and season (FACT, S-220)**
- Hull: 9th, P12 4-5-3, 17 pts, GF 16, GA 13, GD +3.
- Forest: 15th, P12 3-3-6, 12 pts, GF 12, GA 17, GD -5.

**Home/away splits, league (DERIVED, R-306 / R-393)**

| | n | W-D-L | GF/g | GA/g | O2.5 | BTTS | CS | Failed to score |
|---|---|---|---|---|---|---|---|---|
| Hull home | 6 | 2-4-0 | 1.50 | 0.83 | 2/6 | 3/6 | 3/6 | 1/6 |
| Hull away | 6 | 2-1-3 | 1.17 | 1.33 | 3/6 | 3/6 | 1/6 | 2/6 |
| Forest away | 6 | 1-2-3 | 1.00 | 1.83 | 3/6 | 4/6 | 0/6 | 2/6 |
| Forest home | 6 | 2-1-3 | 1.00 | 1.00 | 2/6 | 2/6 | 1/6 | 4/6 |

- Hull are unbeaten at home in the league (FACT, R-306): Brighton 2-0, Ipswich 2-2, Brentford 1-1, Everton 2-2, Aston Villa 0-0, Man Utd 2-0. Hull drew 4 of 6.
- Forest's away league results (FACT, R-393): Bournemouth 0-2, Brentford 0-2, Ipswich 1-1, Palace 1-3, Aston Villa 2-1, Liverpool 2-2. Forest have no away clean sheet.

**Recent form, league, last 5 (FACT, S-220)**
- Hull: D 1-1 v Brentford, D 2-2 v Ipswich, L 0-1 at Arsenal, W 2-0 v Brighton, W 3-2 at Palace (11-29).
- Forest: D 1-1 at Ipswich, L 0-2 at Brentford, W 3-1 v Man City, L 0-2 at Bournemouth, W 3-2 v Chelsea (11-27).
- Forest have alternated wins and losses recently.

**H2H (FACT, S-220, "NFO leads series 3-1-1")** All five meetings are from the Championship era (2019–2022), so their relevance is low:
- 1-1 (2022-05-07, at Hull).
- Forest 2-1 (2021-12-18).
- Hull 0-2 Forest (2019-12-26).
- Forest 1-2 Hull (2019-10-23).
- Forest 3-0 (2019-03-09).

**Key players (FACT, S-220)**
- Hull: McBurnie 5 goals and 3 assists; Belloumi 3 goals, 3 assists and 28 shots; GK Tzolakis 50 saves. That is the highest save count among the eight teams covered, which suggests Hull concede a lot of shots on target.
- Forest: Gibbs-White 3 goals and 3 assists; Delap 3 goals and 29 shots; Sels 25 saves.

**Schedule (FACT, F-306 / F-393)**
- Hull: last played 11-29. Next 12-05 at Bournemouth.
- Forest: last played 11-27, so 5 days' rest versus Hull's 3. Next 12-05 v Brighton.
- No European football for either club appears in their listed fixtures.

**Injuries and lineups:** UNKNOWN (I-306 and I-393 empty). The search only found an undated Yorkshire Post headline about Forest missing five players at Hull. I could not tie it to this season, so it is excluded.

**Inferences**
- INFERENCE: The evidence leans against Forest winning away. Forest are 1-2-3 away, Hull are unbeaten at home, Hull are 5 points better off and Hull have the better goal difference. The only Forest points in its favour are the extra rest day and wins over Man City and Chelsea at home, not away.
- INFERENCE: The draw has a structurally large share here. Hull have drawn 4 of 6 at home and 5 of 12 overall.
- INFERENCE: Results splits lean towards a low-to-mid total (Hull home O2.5 2/6). Small samples (n=6) make every split here weak evidence.
- UNKNOWN: xG/xGA, lineups and any suspensions.

---

## 3. Crystal Palace vs Chelsea

Premier League. Chelsea (home) v Crystal Palace (away). Kick-off 2026-12-02T19:30Z, Stamford Bridge [S-222].

**Table and season (FACT, S-222)**
- Chelsea: 11th, P12 5-1-6, 16 pts, GF 22, GA 23, GD -1.
- Palace: 20th (bottom), P12 2-1-9, 7 pts, GF 14, GA 30, GD -16.

**Home/away splits, league (DERIVED, R-363 / R-384)**

| | n | W-D-L | GF/g | GA/g | O2.5 | BTTS | CS | Failed to score |
|---|---|---|---|---|---|---|---|---|
| Chelsea home | 6 | 3-1-2 | 2.33 | 2.00 | 4/6 | 4/6 | 1/6 | 1/6 |
| Chelsea away | 6 | 2-0-4 | 1.33 | 1.83 | 4/6 | 3/6 | 1/6 | 2/6 |
| Palace away | 6 | 1-1-4 | 0.83 | 2.33 | 3/6 | 2/6 | 1/6 | 4/6 |
| Palace home | 6 | 1-0-5 | 1.50 | 2.67 | 5/6 | 5/6 | 0/6 | 1/6 |

- Chelsea's home league results (FACT, R-363): Leeds 1-4, Man Utd 2-0, Tottenham 0-2, Bournemouth 5-1, Hull 2-2, Brighton 4-3.
- Palace's away league results (FACT, R-384): Coventry 2-3, Tottenham 0-2, Brighton 0-5, Leeds 0-0, Fulham 3-2, Everton 0-2.

**Recent form (FACT, S-222)**
- Chelsea's ESPN form string is LLLWL. In all competitions they have lost 4 of their last 5:
  - Carabao Cup at Liverpool, 1-1, recorded as a loss (presumably on penalties).
  - W 2-0 v Man Utd.
  - L 0-1 at Sunderland.
  - L 1-4 v Leeds.
  - L 2-3 at Forest (11-27).
- Palace, last 5:
  - D 1-1 v Hoffenheim (UEL).
  - L 1-3 v Liverpool.
  - L 2-3 at Coventry.
  - W 2-1 v Real Sociedad (UEL, 11-26).
  - L 2-3 v Hull (11-29).

**H2H (FACT, S-222, "CHE leads 2-0-3")**
- Palace 1-3 Chelsea (2026-01-25).
- Chelsea 0-0 Palace (2025-08-17).
- Palace 1-1 Chelsea (2025-01-04).
- Chelsea 1-1 Palace (2024-09-01).
- Palace 1-3 Chelsea (2024-02-12).
- Chelsea are unbeaten in the last 5 meetings, but the last 2 at Stamford Bridge were draws.

**Key players (FACT, S-222)**
- Chelsea: Morgan Rogers 5 goals and 30 shots; João Pedro 5 goals and 3 assists in only 6 matches (availability history should be checked); Palmer 3 assists and 30 shots; GK E. Martínez 33 saves, with Penders 8 saves (two keepers used).
- Palace: Strand Larsen 3 goals; Kamada 3 assists; Henderson 30 saves, with Benítez 14 saves (two keepers used).

**Schedule and congestion (FACT, S-222 / F-363 / F-384)**
- Chelsea: last played 11-27, so 5 days' rest. Next 12-05 v Liverpool, then 12-12 at Man City.
- Palace: played a UEL match on 11-26 and then an EPL match on 11-29, so 3 days' rest and their third game in 7 days. Next 12-05 at Aston Villa and 12-10 at Jagiellonia (UEL).

**Injuries and lineups:** UNKNOWN (I-363 and I-384 empty; searches only found 2025-26 articles, which were excluded).

**Inferences**
- INFERENCE: Chelsea have the edge on rest (5 days v 3) and on table position. Palace have the worst defence in the league (2.50 GA/g) and score little away (0.83 GF/g; failed to score in 4/6 away games).
- INFERENCE: Chelsea's own defence is poor (GA 1.92/g, only 2 clean sheets) and their form is bad (1 win in 5). This is a classic "favourite with fragile form" spot, and the result market carries more variance than the table suggests.
- INFERENCE: Chelsea team totals and Chelsea goals look better supported than BTTS. BTTS is mixed: Chelsea home 4/6, Palace away 2/6.
- UNKNOWN: whether Chelsea rotate before Liverpool on 12-05, and the status of Palmer and João Pedro.

---

## 4. Real Madrid vs Real Sociedad

LaLiga. Real Sociedad (home) v Real Madrid (away). Kick-off 2026-12-02T18:00Z, Reale Arena [S-698].

**Table and season (FACT, S-698)**
- Real Madrid: 3rd, P14 11-0-3, 33 pts, GF 34, GA 13, GD +21. They are 6 points behind leaders Barcelona (39).
- Real Sociedad: 6th, P14 7-1-6, 22 pts, GF 25, GA 27, GD -2.

**Home/away splits, league (DERIVED, R-89 / R-86)**

| | n | W-D-L | GF/g | GA/g | O2.5 | BTTS | CS | Failed to score |
|---|---|---|---|---|---|---|---|---|
| Real Sociedad home | 7 | 4-1-2 | 1.43 | 1.57 | 5/7 | 4/7 | 2/7 | 2/7 |
| Real Sociedad away | 7 | 3-0-4 | 2.14 | 2.29 | 6/7 | 6/7 | 0/7 | 1/7 |
| Real Madrid away | 7 | 5-0-2 | 2.00 | 1.00 | 6/7 | 4/7 | 2/7 | 1/7 |
| Real Madrid home | 7 | 6-0-1 | 2.86 | 0.86 | 6/7 | 5/7 | 2/7 | 0/7 |

- DERIVED: Over 2.5 goals in 12/14 Real Madrid league games and 11/14 Real Sociedad league games. Real Madrid have **zero draws** in 14 league games. Real Sociedad have 1.
- Real Madrid's away league results (FACT, R-86): Valencia 3-0, Racing 3-0, Barcelona 2-1, Atlético 1-2, Elche 3-2, Betis 0-1, Espanyol 2-1.
- Real Sociedad's home league results (FACT, R-89): Sevilla 2-4, Rayo 1-0, Levante 2-1, Deportivo 3-2, Atlético 0-3, Celta 0-0, Espanyol 2-1.

**Recent form (FACT, S-698)**
- Real Madrid: W 3-2 at AEK (UCL), W 3-0 at Valencia, W 2-1 v Celta, W 5-1 v PSV (UCL), L 1-2 v Alavés (11-28).
- Real Sociedad: D 1-1 v Lyon (UEL), W 1-0 v Rayo, L 2-3 at Racing, L 1-2 at Palace (UEL, 11-26), L 2-4 v Sevilla (11-29). That is 3 straight defeats.

**H2H (FACT, S-698, "RMA leads series 4-1")**
- Real Madrid 4-1 Real Sociedad (2026-08-26).
- Real Madrid 4-1 Real Sociedad (2026-02-14).
- Real Sociedad 1-2 Real Madrid (2025-09-13).
- Real Madrid 2-0 Real Sociedad (2025-05-24).
- Real Madrid 4-4 Real Sociedad aet (2025-04-01, cup).
- Madrid have won 4 of the last 5 within 90 minutes. Four of those five had 3+ goals.

**Key players (FACT, S-698)**
- Real Madrid: Mbappé 14 goals in 14 matches and 73 shots; Bellingham 5 goals and 4 assists; Güler 4 assists; Courtois 35 saves.
- Real Sociedad: Sučić 5 goals; Óskarsson 4 goals; Oyarzabal 4 assists and 33 shots; Remiro 44 saves.

**Schedule and congestion (FACT, S-698 / F-89 / F-86)**
- Real Madrid: last played 11-28, so 4 days' rest. Next 12-06 at Athletic Club, then 12-09 at Arsenal (UCL).
- Real Sociedad: played 11-26 (UEL) and 11-29, so 3 days' rest and their third game in 7 days. Next 12-05 at Villarreal and 12-10 v Torreense (UEL).

**Injuries and lineups:** UNKNOWN (I-89 and I-86 empty). Search results only returned official Real Madrid squad lists for earlier meetings (Feb 2026 and Aug 2026), which are not evidence for this match.

**Inferences**
- INFERENCE: This event has the strongest statistical signal of the four. A high-scoring profile is consistent across both teams' league splits and the H2H. Madrid's away record (5-0-2, 2.00 GF/g) faces a Sociedad side conceding 1.57/g at home and on 3 straight defeats with heavier legs.
- INFERENCE: The goals-based markets (Madrid team total, match over 2.5) are better supported by the data than the 1X2 alone. Madrid lost two of seven away games (Atlético, Betis) and lost at home to Alavés last time out.
- INFERENCE: Madrid's dependence on Mbappé is extreme (14 of 34 league goals, about 41%). Any absence or rotation before Athletic and Arsenal would materially change the forecast, and that status is UNKNOWN.

---

## Cross-event summary (stats only, no pricing)

This is my ranking by strength and consistency of statistical evidence. It is not a betting recommendation.

1. **Event 4, Real Sociedad v Real Madrid.** The largest samples (n=14). The goals profile is consistent across splits and H2H, and the congestion asymmetry favours Madrid.
2. **Event 1, Liverpool v Sunderland.** The quality gap is large and Sunderland's attack is weak. However, Liverpool's home scoring is erratic and there is rotation risk ahead of Chelsea.
3. **Event 3, Chelsea v Crystal Palace.** The table and rest favour Chelsea, but Chelsea's form and defence are poor, so variance is high.
4. **Event 2, Hull City v Nottingham Forest.** Small, mixed samples. The H2H is irrelevant (Championship era). The strongest data point is Hull's unbeaten, draw-heavy home record.

**Correlation notes for later stages (INFERENCE):**
- Events 1 and 3 are linked by a shared next opponent (Liverpool at Chelsea, 12-05). Both teams could rotate on this matchday, so lineup news for one is relevant to the other.
- All three EPL matches kick off at the same time.

## Unanswered questions for stages 2 and 3

- Confirmed XIs, which are typically published about 60 minutes before kick-off (18:30Z for EPL, 17:00Z for LaLiga). Re-check at that time.
- Injury and suspension lists for all 8 teams. No reliable current source was found.
- xG/xGA, pressing (PPDA) and set-piece data. Not retrieved: ESPN exposes no xG here, and there wasn't time to verify other providers.
- Odds in the brief (DraftKings feed) were **not** checked in this stage. That is stage 2's job.

## Agent

- **Role:** Stage 1 of 3, stats specialist (own seat, no pricing).
- **Model:** Claude Opus 5.5 (`claude-opus-5-5`), running as a single agent in Claude Code. No other agents or stages ran in this assignment. Stage 2 (markets/odds) and stage 3 (risk review, probability/EV) have **not** run and are not claimed.
- **Method:**
  - Fetched ESPN public API summaries, team schedules and injury endpoints at 2026-12-02T12:00–12:01Z.
  - Computed splits from completed league results.
  - Ran web searches for team news; all results were stale or undated and were excluded.
- **Findings:** See the per-event sections. Real Madrid's goal-heavy away profile is the strongest stats signal, and Hull–Forest is the weakest.
- **Disagreements:** None within this stage, since there was a single agent. The brief's feed odds have not been reconciled with this report; that is for stage 2/3.
- **Gaps:**
  - No injury, suspension or lineup data.
  - No xG/xGA, pressing or set-piece metrics.
  - Home/away samples are small (n=6–7).
  - ESPN's Carabao Cup entry for Chelsea at Liverpool (1-1, recorded as L) is presumed to be a shoot-out and was not verified.
  - The 2026-07-25 Liverpool–Sunderland meeting's competition was not stated by the source.
  - The calibration note in the brief (stated probability 73.2% vs 100% hit rate, n small) is for stage 3. It was not used as evidence here.
