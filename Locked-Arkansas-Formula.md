# Locked Arkansas Formula

> **\*All 2026 figures are UNOFFICIAL.** Arkansas Secretary of State (SOS) election results system (arkansas.tally-enr.com), county data downloaded Nov 27, 2026 11:27 AM CT (895,505 ballots cast); not yet certified statewide, so numbers can still change. **Arkansas has no party registration:** every D on these pages is the **Democratic primary share, a stand-in, never official registration** = Democratic ÷ (Democratic + Republican) U.S. Senate primary votes, March 3, 2026 preferential primary, per county. **Treating the removed votes as injected votes is the analyst's hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing.

## The locked Arkansas equation

- **D** = Democratic primary share, the **stand-in** for party registration (Arkansas has none): Democratic ÷ (Democratic + Republican) U.S. Senate primary votes × 100, per county, March 3, 2026.
- **S** = Democratic candidate votes ÷ total ballots cast in the county × 100. Denominator: **total ballots cast** (SOS turnout), used for every race.
- **G (gap)** = S − D, in percentage points.
- **Arkansas line:** G = m × (D/100) + b. **m** is the multiplier (coefficient); **b** is the offset (constant). Fit by ordinary least squares, unweighted, across all 75 counties, Arkansas SOS data only, one fit per race.
- **Locked:** the constants below come from the Nov 27, 2026 11:27 AM CT SOS download. They are frozen for this edition; if the canvass changes the counts, the fit is re-run and the edition changes.

**Arkansas equation (Governor 2026\*): G = -49.4015 × (D/100) + 18.5029.** Arkansas constant (offset) = **18.5029**.

| Race | Candidates (D vs R) | m (multiplier) | SE of m | **b (offset, pts)** | SE of b | R² | Average absolute residual (pts) | Counties above line |
|---|---|---|---|---|---|---|---|---|
| Governor 2026\* | Fred Love vs Sarah Huckabee Sanders | -49.4015 | 2.95 | **18.5029** | 0.94 | 0.794 | 4.36 | 34 of 75 |
| U.S. Senate 2026\* | Hallie Shoffner vs Tom Cotton | -52.2762 | 2.79 | **22.3979** | 0.89 | 0.828 | 4.33 | 35 of 75 |
| Secretary of State 2026\* | Kelly Grappe vs Kim Hammer | -52.4247 | 2.74 | **19.7829** | 0.87 | 0.834 | 4.17 | 34 of 75 |

## The same line in share (surplus) form

Because G = S − D, the line can be written for S directly: **S = (100 + m) × (D/100) + b**. The offset b and every county's residual are identical in both forms.

| Race | Share form |
|---|---|
| Governor 2026\* | S = 50.5985 × (D/100) + 18.5029 |
| U.S. Senate 2026\* | S = 47.7238 × (D/100) + 22.3979 |
| Secretary of State 2026\* | S = 47.5753 × (D/100) + 19.7829 |

## Is it tight enough to lock?

All three 2026\* lines explain about four-fifths of the county-to-county spread in the gap (R² 0.794 to 0.834). The average county sits 4.17 to 4.36 points from its line. The offset is many standard errors from zero in every race. That is tight for county election data, so the lines are locked for this edition, with two cautions: 2026 is unofficial, and the fit is to a stand-in, not registration.

## How to apply it to one county (template)

| Line | Step | Value |
|---|---|---|
| 1 | Democratic votes ÷ ballots cast × 100 = S | ____ |
| 2 | Dem primary votes ÷ (Dem + Rep primary votes) × 100 = D (stand-in) | ____ |
| 3 | S − D = G | ____ |
| 4 | -49.4015 × (line 2 ÷ 100) + 18.5029 = line value | ____ |
| 5 | line 3 − line 4 = residual | ____ |
| 6 | line 5 + 18.5029 = removal (pts); 0 if negative | ____ |
| 7 | line 6 ÷ 100 × ballots cast = removal votes | ____ |

Worked example (Pulaski, Governor 2026\*): see [Reverse Math](Reverse-Math#worked-example-pulaski-county-governor-2026).

## The same equation on prior cycles (hypothesis comparison)

Same stand-in definition (the 2022 U.S. Senate primary; for 2018, the Governor primary, the closest statewide primary with both parties), same ballots denominator, refit on each cycle's own 75 counties. 2018 and 2022 are certified results.

| Cycle | Race (Dem candidate) | m | b (offset) | R² | Average absolute residual | Full-reversal removal | Zeroed | Over-ballot |
|---|---|---|---|---|---|---|---|---|
| 2018 | Governor (Jared K. Henderson) | -71.3385 | 16.8392 | 0.881 | 5.48 | 195,036 | Pike, Scott | Fulton +25, Johnson +18, Scott +1 |
| 2022 | Governor (Chris Jones) | -52.7328 | 18.6990 | 0.778 | 4.39 | 224,536 | none | Yell +256 |
| 2022 | U.S. Senate (Natalie James) | -54.2435 | 15.6747 | 0.816 | 4.02 | 188,505 | none | Yell +229 |
| 2026\* | Governor (Fred Love)\* | -49.4015 | 18.5029 | 0.794 | 4.36 | 191,853 | none | none |
| 2026\* | U.S. Senate (Hallie Shoffner)\* | -52.2762 | 22.3979 | 0.828 | 4.33 | 234,498 | none | none |
| 2026\* | Secretary of State (Kelly Grappe)\* | -52.4247 | 19.7829 | 0.834 | 4.17 | 206,701 | none | none |

**Source disagreement, disclosed (White and Conway, 2022).** In the SOS bulk download for 2022, White and Conway counties have precinct rows that add up to more votes than that file's own ballots cast, which is impossible (Conway: Democratic 2,309 (bulk) vs 2,176 (API), race total 6,952 vs 6,764, bulk ballots 6,820; White: Democratic 4,895 (bulk) vs 4,613 (API), race total 24,278 vs 23,125, bulk ballots 23,300). The SOS results-API county rows do not have this problem, and White County's certified 2022 results match the API, so both passes use the API rows for those counties in 2018 and 2022 (Conway also in 2018). 2026 has no such disagreement: the bulk file and the API agree in every county.

Every prior cycle shows a positive offset and a removal of similar size. That is consistent with the hypothesis and also with ordinary crossover voting in open primaries; this arithmetic cannot tell them apart.

---
[Home](Home) · [Reverse Math](Reverse-Math) · [Floor and Ceiling](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
