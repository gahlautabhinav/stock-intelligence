# Strategy Notes

Weekly review log. Append-only — newest entries at the bottom.

## 2026-10-10

**Backtest: N=100 scored picks, overall direction accuracy 47/100 = 47.0%**

- Upstream Oil: 48% (10/21), CI [28%,68%] — overlaps baseline. No change.
- IT Services: 24% (4/17), CI [10%,47%] — lowest hit rate, but the upper bound touches the 47% baseline, so it does not clear the evidence bar. Closest to a signal; watch next week. No change (1.0x).
- Airlines: 67% (6/9), CI [35%,88%] — overlaps baseline. No change.
- Private Banks: 56% (5/9), CI [27%,81%] — overlaps baseline. No change.
- Gold-linked: 67% (6/9), CI [35%,88%] — overlaps baseline. No change.
- Paints: 62% (5/8), CI [31%,86%] — overlaps baseline. No change.
- Tyres: n=7 (29%) — not enough data yet. No change.
- OMC: n=5 — not enough data. No change.
- Metals: n=4 — not enough data. No change.
- Auto OEM: n=3 — not enough data. No change.
- Defense: n=2, Pharma: n=2 — not enough data. No change.
- Large Cap/Broad Market, Infra, FMCG, Logistics: n=1 each — not enough data. No change.

No sector was flagged BOOST/DEPRIORITIZE, so no miss examples were printed or analysed; no pattern claimed.

Decision: reviewed, no sector cleared the evidence bar. All weights unchanged at 1.0x this week.

## 2026-10-17

**Backtest: N=105 scored picks, overall direction accuracy 48/105 = 45.7%**

- Upstream Oil: 50% (11/22), CI [31%,69%] — overlaps baseline. No change.
- IT Services: 24% (4/17), CI [10%,47%] — lowest rate, but CI upper bound still overlaps the 46% baseline. Did not clear the evidence bar; no weight change. Worth watching: if it persists as n grows it may cross the threshold.
- Airlines: 55% (6/11), CI [28%,79%] — overlaps baseline. No change.
- Paints: 50% (5/10), CI [24%,76%] — overlaps baseline. No change.
- Private Banks: 56% (5/9), CI [27%,81%] — overlaps baseline. No change.
- Gold-linked: 67% (6/9), CI [35%,88%] — overlaps baseline. No change.
- Tyres: n=7 (29%) — not enough data yet. No change.
- OMC: n=5 — not enough data. No change.
- Metals: n=4 — not enough data. No change.
- Auto OEM: n=3 — not enough data. No change.
- Defense: n=2 — not enough data. No change.
- Pharma: n=2 — not enough data. No change.
- Large Cap/Broad Market, Infra, FMCG, Logistics: n=1 each — not enough data. No change.

No sector was flagged BOOST/DEPRIORITIZE, so no miss examples were surfaced and no causal pattern was investigated.

Decision: reviewed, no sector cleared the evidence bar. All weights unchanged at 1.0x. Overall accuracy is slightly below 50%, which is itself worth noting honestly: at this sample size the system has no demonstrated directional edge.

## 2026-10-24

**Backtest: N=116 scored picks, overall direction accuracy 53/116 = 45.7%**

- Upstream Oil: 50% (n=28), CI [33%,67%] — overlaps baseline. No change.
- IT Services: 22% (4/18), CI [9%,45%] — below baseline, weight -> 0.77x.
  The 3 miss examples shown are all bullish calls built on rupee weakness (USD/INR 94-96) and/or a Nasdaq rally (INFY 06-23, HCLTECH 07-10, INFY 07-14). That suggests the "weak INR / strong Nasdaq => IT up" rule is over-triggering, but only 3 examples were inspected, so this is a hypothesis to revisit, not a basis for a rule change yet.
- Airlines: 58% (n=12), CI [32%,81%] — overlaps baseline. No change.
- Paints: 45% (n=11), CI [21%,72%] — overlaps baseline. No change.
- Private Banks: 56% (n=9), CI [27%,81%] — overlaps baseline. No change.
- Gold-linked: 67% (n=9), CI [35%,88%] — overlaps baseline. No change.
- Tyres: 38% (n=8), CI [14%,69%] — overlaps baseline. No change.
- OMC n=5, Metals n=4, Auto OEM n=3, Pharma n=3, Defense n=2, Large Cap/Broad Market n=1, Infra n=1, FMCG n=1, Logistics n=1 — insufficient data. No change.

Decision: accepted the mechanical proposal. IT Services reweighted to 0.77x; all other sectors unchanged at 1.0x this week.

## 2026-10-31

**Backtest 2026-10-31: N=124 scored picks, overall direction accuracy 57/124 = 46.0%**

- IT Services: 22% (4/18), CI [9%,45%] — stays below baseline, weight -> 0.76x.
  All 3 miss examples are macro-driven calls (Nasdaq rally and/or USD/INR weakness at 94-96, one with an upcoming Q1 result) that did not produce the expected move. Suggests the USD/INR / Nasdaq tailwind rule is over-trusted for IT; worth revisiting the threshold at a future review, not acting on it yet.
- Upstream Oil: 47% (n=30), CI [30%,64%] — overlaps baseline. No change.
- Airlines: 60% (n=15), CI [36%,80%] — overlaps baseline. No change.
- Paints: 50% (n=14), CI [27%,73%] — overlaps baseline. No change.
- Private Banks: 56% (n=9), CI [27%,81%] — overlaps baseline. No change.
- Gold-linked: 67% (n=9), CI [35%,88%] — overlaps baseline. No change.
- Tyres: 38% (n=8), CI [14%,69%] — overlaps baseline. No change.
- OMC n=5, Metals n=4, Auto OEM n=3, Pharma n=3, Defense n=2, Large Cap/Broad Market n=1, Infra n=1, FMCG n=1, Logistics n=1 — not enough data yet. No change.

Decision: IT Services reweighted to 0.76x (mechanical proposal accepted). All other sectors unchanged at 1.0x this week.

## 2026-11-07

**Backtest 2026-11-07: N=152 scored picks, overall direction accuracy 71/152 = 46.7%**

- IT Services: 22% (4/18), CI [9%,45%] — entire interval below the 47% baseline, weight -> 0.76x.
  The 3 printed miss examples (INFY 06-23, HCLTECH 07-10, INFY 07-14) all rest on a macro-currency or Nasdaq narrative (weak USD/INR, Nasdaq rally) that did not translate into the expected move; 2 of 3 are INFY with a rupee-weakness thesis. Only 3 examples were shown, so this is suggestive, not conclusive — worth revisiting the USD/INR and Nasdaq rules at a future review, not acting on yet.
- Upstream Oil: 42% (14/33), CI [27%,59%] — overlaps baseline. No change.
- Airlines: 62% (13/21), CI [41%,79%] — overlaps baseline. No change.
- Paints: 50% (9/18), CI [29%,71%] — overlaps baseline. No change.
- Tyres: 43% (6/14), CI [21%,67%] — overlaps baseline. No change.
- Gold-linked: 67% (8/12), CI [39%,86%] — overlaps baseline. No change.
- Private Banks: 56% (5/9), CI [27%,81%] — overlaps baseline. No change.
- OMC n=6, Metals n=5, Pharma n=4, Auto OEM n=3, FMCG n=3, Defense n=2, Large Cap/Broad Market n=1, Infra n=1, Fertilizer n=1, Logistics n=1 — not enough data yet. No change.

Decision: reweighted IT Services to 0.76x (mechanical proposal accepted). All other sectors unchanged this week; no other sector cleared the evidence bar.

## 2026-11-14

## Weekly strategy review — 2026-11-14

**Backtest: N=159 scored picks, overall direction accuracy 76/159 = 47.8%**

Gate: a sector moves only if n >= 8 and its 95% Wilson CI sits entirely above or entirely below the overall baseline. No sector cleared the gate this week.

Sectors with enough data (n >= 8):
- Upstream Oil: 43% (15/35), CI [28%,59%] — overlaps baseline. No change.
- Airlines: 62% (13/21), CI [41%,79%] — overlaps baseline. No change.
- IT Services: 30% (6/20), CI [15%,52%] — overlaps baseline, but only just (upper bound 52% vs baseline 48%). No change this week; this is the bucket most likely to flip to DEPRIORITIZE if the next few IT picks miss. Not acting on it until the gate clears.
- Paints: 50% (9/18), CI [29%,71%] — overlaps baseline. No change.
- Tyres: 43% (6/14), CI [21%,67%] — overlaps baseline. No change.
- Gold-linked: 64% (9/14), CI [39%,84%] — overlaps baseline. No change.
- Private Banks: 60% (6/10), CI [31%,83%] — overlaps baseline. No change.

Sectors below the n >= 8 threshold (weight held at 1.0 by rule):
- OMC: n=6, 50% (3/6). Not enough data yet.
- Metals: n=5, 60% (3/5). Not enough data yet.
- Pharma: n=4, 50% (2/4). Not enough data yet.
- Auto OEM: n=3, 33% (1/3). Not enough data yet.
- FMCG: n=3, 67% (2/3). Not enough data yet.
- Defense: n=2, 0% (0/2). Not enough data yet.
- Large Cap/Broad Market: n=1, 100% (1/1). Not enough data yet.
- Infra: n=1, 0% (0/1). Not enough data yet.
- Fertilizer: n=1, 0% (0/1). Not enough data yet.
- Logistics: n=1, 0% (0/1). Not enough data yet.

Observations (not acted on):
- Overall direction accuracy of 47.8% is below a coin flip. That is a system-level finding, not a sector-level one, and the per-sector reweighting mechanism cannot fix it. Worth a human look at whether the morning agent's rulebook or the target_pct sign convention is systematically off.
- Coverage is concentrated: Upstream Oil, Airlines, IT Services and Paints account for 94 of 159 scored picks (59%). Ten sectors have fewer than 8 samples, so most of the rulebook is still untested.
- Nothing was flagged BOOST or DEPRIORITIZE, so no MISS_EXAMPLE lines were printed and no catalyst-level pattern review was possible this week.

Decision: reviewed, no sector cleared the evidence bar. All 17 reported sectors held at 1.0x.

## 2026-11-21

## Weekly review — 2026-11-21

**Backtest: N=167 scored picks, overall direction accuracy 79/167 = 47.3%**

- Upstream Oil: 43% (15/35), CI [28%,59%] — overlaps baseline. No change.
- Airlines: 58% (14/24), CI [39%,76%] — overlaps baseline. No change.
- Paints: 48% (10/21), CI [28%,68%] — overlaps baseline. No change.
- IT Services: 30% (6/20), CI [15%,52%] — overlaps baseline (upper bound 52% vs 47% baseline). No change.
  Weakest of the larger buckets; worth watching — a few more misses would push the CI fully below baseline.
- Tyres: 43% (6/14), CI [21%,67%] — overlaps baseline. No change.
- Gold-linked: 64% (9/14), CI [39%,84%] — overlaps baseline. No change.
- Private Banks: 60% (6/10), CI [31%,83%] — overlaps baseline. No change.
- OMC: n=6 — not enough data yet. No change.
- Metals: n=5 — not enough data yet. No change.
- Pharma: n=5 — not enough data yet. No change.
- FMCG: n=4 — not enough data yet. No change.
- Auto OEM: n=3 — not enough data yet. No change.
- Defense: n=2 — not enough data yet. No change.
- Large Cap/Broad Market, Infra, Fertilizer, Logistics: n=1 each — not enough data yet. No change.

Observation: overall direction accuracy (47.3%) is below a coin flip. That is a system-level
signal, not a sector-level one, and this review's sector weights cannot address it.

Decision: reviewed, no sector cleared the evidence bar. All weights held at 1.0x this week.

## 2026-11-28

## Weekly strategy review — 2026-11-28

**Backtest: N=177 scored picks, overall direction accuracy 84/177 = 47.5%**

- Upstream Oil: 44% (16/36), CI [30%,60%] — overlaps baseline. No change.
- Airlines: 58% (15/26), CI [39%,74%] — overlaps baseline. No change.
- Paints: 48% (11/23), CI [29%,67%] — overlaps baseline. No change.
- IT Services: 30% (6/20), CI [15%,52%] — overlaps baseline (upper bound 52% > 47.5%). No change.
  Weakest sector with enough samples; worth watching. If it keeps missing at this rate, a few more
  samples would push the CI fully below baseline. No miss examples were printed (not flagged), so no cause is claimed.
- Gold-linked: 56% (9/16), CI [33%,77%] — overlaps baseline. No change.
- Tyres: 43% (6/14), CI [21%,67%] — overlaps baseline. No change.
- Private Banks: 64% (7/11), CI [35%,85%] — overlaps baseline. No change.
- OMC: n=6 (50%) — not enough data yet. No change.
- FMCG: n=6 (67%) — not enough data yet. No change.
- Metals: n=5 (60%) — not enough data yet. No change.
- Pharma: n=5 (40%) — not enough data yet. No change.
- Auto OEM: n=3 (33%) — not enough data yet. No change.
- Defense: n=2 (0%) — not enough data yet. No change.
- Large Cap/Broad Market, Infra, Fertilizer, Logistics: n=1 each — not enough data yet. No change.

Observation: overall direction accuracy (47.5%) is below a 50% coin flip. With n=177 the 95% CI is
roughly [40%,55%], so this is not evidence the system is worse than chance, but there is also no
evidence yet of any directional edge overall. Sector reweighting only redistributes picks between
sectors relative to this baseline; it can't create an edge.

Decision: no sector cleared the evidence bar this week. All weights held at 1.0x.

## 2026-12-05

## Weekly strategy review — 2026-12-05

**Backtest: N=184 scored picks, overall direction accuracy 86/184 = 46.7%**

- Upstream Oil: 43% (16/37), CI [29%,59%] — overlaps baseline. No change.
- Airlines: 58% (15/26), CI [39%,74%] — overlaps baseline. No change.
- IT Services: 32% (8/25), CI [17%,52%] — overlaps baseline (upper bound 52% vs baseline 47%). No change. Weakest large bucket; worth watching, but it has not cleared the evidence bar.
- Paints: 48% (11/23), CI [29%,67%] — overlaps baseline. No change.
- Gold-linked: 53% (9/17), CI [31%,74%] — overlaps baseline. No change.
- Tyres: 43% (6/14), CI [21%,67%] — overlaps baseline. No change.
- Private Banks: 64% (7/11), CI [35%,85%] — overlaps baseline. No change.
- OMC: n=6 (50%) — not enough data yet. No change.
- FMCG: n=6 (67%) — not enough data yet. No change.
- Metals: n=5 (60%) — not enough data yet. No change.
- Pharma: n=5 (40%) — not enough data yet. No change.
- Auto OEM: n=3 (33%) — not enough data yet. No change.
- Defense: n=2 (0%) — not enough data yet. No change.
- Large Cap/Broad Market: n=1 (100%) — not enough data yet. No change.
- Infra: n=1 (0%) — not enough data yet. No change.
- Fertilizer: n=1 (0%) — not enough data yet. No change.
- Logistics: n=1 (0%) — not enough data yet. No change.

Observation: overall direction accuracy (46.7%) sits below a coin flip. With N=184 the 95% CI is roughly [40%,54%], so this is not yet distinguishable from 50% either way — but it is not evidence of edge. Sector reweighting cannot fix a system-wide baseline; if this persists, the place to look is the shared correlation rulebook rather than any single sector.

Decision: reviewed, no sector cleared the evidence bar. All weights held at 1.0x this week. No MISS_EXAMPLE lines were printed (no sector flagged), so no per-sector cause analysis was done.

## 2026-12-12

**Weekly review 2026-12-12 — Backtest: N=190 scored picks, overall direction accuracy 91/190 = 47.9%**

Overall accuracy is slightly below a coin flip. No sector cleared the evidence bar (n>=8 and 95% Wilson CI fully above or below the 48% baseline).

- Upstream Oil: 46% (n=39), CI [32%,61%] — overlaps baseline. No change.
- Airlines: 59% (n=27), CI [41%,75%] — overlaps baseline. No change.
- IT Services: 32% (n=25), CI [17%,52%] — overlaps baseline, but the point estimate is the weakest of the large buckets and the CI upper bound only just reaches baseline. Worth watching; not acting on it yet.
- Paints: 50% (n=24), CI [31%,69%] — overlaps baseline. No change.
- Gold-linked: 56% (n=18), CI [34%,75%] — overlaps baseline. No change.
- Tyres: 43% (n=14), CI [21%,67%] — overlaps baseline. No change.
- Private Banks: 64% (n=11), CI [35%,85%] — overlaps baseline. No change.
- FMCG: n=7 (57%) — not enough data. No change.
- OMC: n=6 (50%) — not enough data. No change.
- Metals: n=5 (60%) — not enough data. No change.
- Pharma: n=5 (40%) — not enough data. No change.
- Auto OEM: n=3 (33%) — not enough data. No change.
- Defense: n=2 (0%) — not enough data. No change.
- Large Cap/Broad Market, Infra, Fertilizer, Logistics: n=1 each — not enough data. No change.

Decision: reviewed, no sector cleared the evidence bar. All weights held at 1.0x. No MISS_EXAMPLE lines were printed (no flagged sectors), so no catalyst-pattern analysis was possible this week. No clear signal yet.

## 2026-12-19

## Weekly strategy review — 2026-12-19

**Backtest: N=192 scored picks, overall direction accuracy 93/192 = 48.4%**

- Upstream Oil: 46% (n=39), CI [32%,61%] — overlaps baseline. No change.
- Airlines: 59% (n=27), CI [41%,75%] — overlaps baseline. No change.
- IT Services: 37% (n=27), CI [22%,56%] — overlaps baseline (upper bound 56% > 48%). No change. Weakest of the larger buckets; watch it, but the gate was not cleared.
- Paints: 50% (n=24), CI [31%,69%] — overlaps baseline. No change.
- Gold-linked: 56% (n=18), CI [34%,75%] — overlaps baseline. No change.
- Tyres: 43% (n=14), CI [21%,67%] — overlaps baseline. No change.
- Private Banks: 64% (n=11), CI [35%,85%] — overlaps baseline. No change.
- FMCG: n=7 — not enough data yet. No change.
- OMC: n=6 — not enough data yet. No change.
- Metals: n=5 — not enough data yet. No change.
- Pharma: n=5 — not enough data yet. No change.
- Auto OEM: n=3 — not enough data yet. No change.
- Defense: n=2 — not enough data yet. No change.
- Large Cap/Broad Market: n=1 — not enough data yet. No change.
- Infra: n=1 — not enough data yet. No change.
- Fertilizer: n=1 — not enough data yet. No change.
- Logistics: n=1 — not enough data yet. No change.

Observation: overall direction accuracy (48.4%) is statistically indistinguishable from a coin flip at N=192 (95% CI roughly 41%–55%). Sector reweighting cannot fix that on its own; the baseline itself is the bigger question for a future review, not something this weekly gate is designed to act on.

Decision: reviewed, no sector cleared the evidence bar. All weights held at 1.0x this week. No MISS_EXAMPLE lines were produced (no sector flagged), so no catalyst-level pattern analysis was done.

## 2026-12-26

**Backtest: N=200 scored picks, overall direction accuracy 96/200 = 48.0%**

All day files loaded (no fetch failures). No sector cleared the evidence bar in either direction.

- Upstream Oil: 45% (18/40), CI [31%,60%] — overlaps baseline. No change.
- IT Services: 35% (11/31), CI [21%,53%] — overlaps baseline. No change. Lowest hit rate among
  sectors with n>=8, but the upper bound (53%) is still above the 48% baseline, so this is not
  yet distinguishable from noise. Not flagged, so no miss examples were examined and no cause is claimed.
- Airlines: 61% (17/28), CI [42%,76%] — overlaps baseline. No change.
- Paints: 50% (12/24), CI [31%,69%] — overlaps baseline. No change.
- Gold-linked: 58% (11/19), CI [36%,77%] — overlaps baseline. No change.
- Tyres: 43% (6/14), CI [21%,67%] — overlaps baseline. No change.
- Private Banks: 64% (7/11), CI [35%,85%] — overlaps baseline. No change.
- FMCG: 57% (4/7), n=7 — not enough data yet. No change.
- Metals: 50% (3/6), n=6 — not enough data yet. No change.
- OMC: 50% (3/6), n=6 — not enough data yet. No change.
- Pharma: 40% (2/5), n=5 — not enough data yet. No change.
- Auto OEM: 33% (1/3), n=3 — not enough data yet. No change.
- Defense: 0% (0/2), n=2 — not enough data yet. No change.
- Large Cap/Broad Market: 100% (1/1), n=1 — not enough data yet. No change.
- Infra: 0% (0/1), n=1 — not enough data yet. No change.
- Fertilizer: 0% (0/1), n=1 — not enough data yet. No change.
- Logistics: 0% (0/1), n=1 — not enough data yet. No change.

Observations (not acted on):
- Overall direction accuracy of 48.0% is statistically indistinguishable from a coin flip at N=200.
  The sector weights are relative to that baseline, so a 1.0x weight means "no better or worse than
  the system's average", not "this sector's calls are reliable".
- Picks are concentrated: Upstream Oil, IT Services, Airlines and Paints account for 123 of 200
  scored picks. Twelve other sectors have 33 picks between them, so most of the rulebook is still untested.

Decision: reviewed, no sector cleared the evidence bar. All 17 sectors held at 1.0x this week;
mechanical proposal accepted as-is with no overrides.

## 2027-01-02

**Backtest: N=207 scored picks, overall direction accuracy 99/207 = 47.8%**

- Upstream Oil: 43% (18/42), CI [29%,58%] — overlaps baseline. No change.
- IT Services: 35% (11/31), CI [21%,53%] — overlaps baseline. No change. Lowest hit rate among the well-sampled sectors, but the upper bound (53%) is still above the 48% baseline, so the evidence bar is not cleared.
- Airlines: 60% (18/30), CI [42%,75%] — overlaps baseline. No change.
- Paints: 50% (13/26), CI [32%,68%] — overlaps baseline. No change.
- Gold-linked: 60% (12/20), CI [39%,78%] — overlaps baseline. No change.
- Tyres: 43% (6/14), CI [21%,67%] — overlaps baseline. No change.
- Private Banks: 64% (7/11), CI [35%,85%] — overlaps baseline. No change.
- FMCG: n=7 (4/7) — not enough data yet. No change.
- Metals: n=6 (3/6) — not enough data yet. No change.
- OMC: n=6 (3/6) — not enough data yet. No change.
- Pharma: n=5 (2/5) — not enough data yet. No change.
- Auto OEM: n=3 (1/3) — not enough data yet. No change.
- Defense: n=2 (0/2) — not enough data yet. No change.
- Large Cap/Broad Market: n=1 (1/1) — not enough data yet. No change.
- Infra: n=1 (0/1) — not enough data yet. No change.
- Fertilizer: n=1 (0/1) — not enough data yet. No change.
- Logistics: n=1 (0/1) — not enough data yet. No change.

Observations (not acted on):
- No sector was flagged BOOST or DEPRIORITIZE, so the backtest printed no miss examples and no catalyst-level pattern analysis was done this week. No clear single cause to report.
- Overall direction accuracy (47.8%) is itself slightly below a coin flip. With N=207 that is not distinguishable from 50%, so this is noted rather than interpreted. Sector weights are measured relative to this baseline and say nothing about whether the system as a whole has an edge.
- All day files loaded; no fetch failures. 17 sectors have at least one scored pick.

Decision: reviewed, no sector cleared the evidence bar. All weights held at 1.0x this week (mechanical proposal accepted as-is, no overrides).
