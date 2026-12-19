# Restart 9 — situational attributes, NYC → Chicago transfer, LightGBM

**Result: the primary test FAILED.** The new attributes (lighting, bars, liquor stores,
night-time activity, police stations, highways, branch hours, ATM and branch age) do not
predict crime near ATMs beyond prior crime when a model trained in New York City is
applied to Chicago. Both logistic regression and LightGBM did *worse* than the
crime-history baseline. The rules were committed to GitHub before any result was seen
([protocol](protocol.md), commit `10648207`); the run was done once.

## What was tested

* **Cohort:** Restart 7 conservative core, 1,790 ATM site-years in NYC, Chicago and LA.
* **Outcomes:** O1 (primary) = any robbery or burglary within 50 m in the year. O2 = any
  incident police coded at an ATM premise within 100 m (Restart 8; NYC and Chicago only).
* **Baseline (M0):** prior-year crime within 50 m and at 200–500 m.
* **M9** = M0 + 15 new attributes, all measured before the outcome year:

| Asked for | Measured as | Source |
|---|---|---|
| Lighting | 311 street-light failure requests within 100 m, previous year | NYC / Chicago / LA 311 |
| Bars, liquor stores | count within 250 m and nearest distance | OpenStreetMap (Dec snapshot) |
| Night-time foot traffic | late-night places and 24/7 places within 250 m; distance to rail/subway | OpenStreetMap |
| Police station | distance to nearest | OpenStreetMap |
| Highway | distance to nearest motorway/trunk | OpenStreetMap |
| Bank-branch hours | hours listed, open weekends, open late | OSM tags of the ATM/bank |
| ATM age | years since the ATM was first mapped; age of co-located FDIC branch | OSM history API; FDIC |
| Cash-load schedule | **not available** (not public) | — |

* **M9F** = M9 + Restart 8 branch deposits and branch presence.
* **Designs:** D1 (primary) train NYC 2024 → test Chicago 2025 (LA 2025 secondary);
  D2 train NYC + Chicago 2024 → test Chicago 2025 (spatially purged folds);
  D3 Restart 7 pooled three-city 2024 → 2025 design.
* **Learners:** L2 logistic regression and LightGBM, both tuned by inner spatial CV.
* **Success rule:** AP gain ≥ 0.01 over logistic M0, Bonferroni lower bound > 0, Brier not worse.

## Primary result — NYC → Chicago 2025, robbery/burglary ≤50 m (212 sites, 87 positives)

| model | average precision | gain vs baseline [Bonferroni 97.5% CI] | passes |
|---|---|---|---|
| Logistic M0 (baseline) | **0.764** | — | — |
| Logistic M9 | 0.712 | −0.052 [−0.115, +0.065] | no |
| LightGBM M9 | 0.731 | −0.033 [−0.084, +0.026] | no |
| LightGBM M0 | 0.742 | −0.022 | — |
| Logistic M9F (+ deposits) | 0.700 | −0.064 | no |

NYC → Los Angeles is worse still: logistic M9 0.680 vs baseline 0.781
(−0.101, 95% CI [−0.200, −0.030]). Adding Chicago 2024 training data (D2) does not help:
logistic M9 0.751 vs 0.768.

## Secondary results (no multiplicity correction across ~45 contrasts)

* **Pooled within-city (D3), robbery/burglary:** no gain. Logistic M9 0.805 vs M0 0.804.
  The new attributes help slightly in NYC (0.820 → 0.831) and hurt in Chicago
  (0.765 → 0.738) and LA (0.785 → 0.713). LightGBM M9 beats *LightGBM* M0
  (+0.016) only because LightGBM's own baseline is weaker than logistic M0.
* **Pooled within-city (D3), ATM-premise crime:** the one positive signal. Logistic M9
  0.248 vs M0 0.188 (+0.060, 95% CI [+0.010, +0.100]). With deposits (M9F) the result is
  0.275–0.281. The gain is mostly NYC (0.212 → 0.277); Chicago moves 0.096 → 0.107 (23 positives).
  It does **not** carry over from NYC to Chicago (D1 O2: logistic M9 −0.016).
  Treat it as a hypothesis for a future frozen test, not a finding.

## Which features mattered (descriptive; LightGBM, NYC → Chicago)

Prior local crime dominates (mean |SHAP| 0.46; permutation AP drop 0.24). Next come
distance to rail, night-time places, distance to liquor stores and ATM mapped age
(SHAP 0.12–0.20), but permuting them barely changes Chicago AP (≤0.02) or makes it
better. The 311 lighting failures, bar counts and branch hours contribute almost nothing.
See [importance.csv](results/importance.csv).

## Why this probably failed

* Prior crime already captures most of what these place attributes measure.
* The cities differ (NYC baseline prevalence 63% in 2024, Chicago 41% in 2025). What
  NYC learns about bars or transit does not transfer to Chicago's layout.
* Small samples: 212 Chicago and 112 LA test sites, so intervals are wide.
* Several measures are proxies. OSM undercounts liquor stores outside NYC.
  311 calls reflect reporting habits as well as darkness. Branch hours are tagged for
  50–56% of NYC sites but only 7–22% in Chicago.

## Ranked 2025 predictions

[results/ranked_2025/](results/ranked_2025/summary.md) lists every test ATM per city with its risk rank, bank name, coordinates, both models' scores and what actually happened in 2025. Produced by `scripts/rank_predictions.py` from the saved predictions (no refitting). Among the 10% of ATMs the past-crime model ranked riskiest, all 21 in Chicago, all 11 in LA and 59 of 61 in NYC had a robbery or burglary within 50 m in 2025 (city rates 41%, 33%, 56%).

## Attribute weightage and NYC + 10% Chicago (exploratory, amendment A3)

[results/weightage/summary.md](results/weightage/summary.md): LightGBM weightage (% of total gain) and Chicago 2025 AP/ROC-AUC. Step 1 (NYC only): LightGBM + attributes AUC 0.773 vs past-crime logistic 0.793. Step 2 (NYC + a random 10% of Chicago 2024, 20 draws): AUC 0.763 vs 0.794; the attribute model was better in 0 of 20 draws. Past crime carries about 40% of the weightage; lighting, bars, liquor-store counts and branch hours carry under 1% each.

## Environment-only models, no past crime (exploratory, amendment A4)

[results/env_only/summary.md](results/env_only/summary.md): the 15 attributes alone, trained on NYC and tested on Chicago 2025. Logistic AUC 0.638 (95% CI 0.551–0.736) and AP 0.550 against chance 0.410. LightGBM AUC 0.565 (0.483–0.658). With 10% of Chicago 2024 added: logistic AUC 0.636, LightGBM 0.582. In LA every interval includes chance. Environment alone carries a weak but real signal for Chicago with logistic regression. Top LightGBM weightage: rail-station distance, late-night places, ATM age and police-station distance.

## XGBoost, environment only (exploratory, amendment A5)

[results/env_only/xgboost/summary.md](results/env_only/xgboost/summary.md): with NYC training, Chicago 2025 AUC is 0.583 (95% CI 0.509–0.668); with 10% of Chicago 2024 added it is 0.588 (0.510–0.679). That is close to LightGBM (0.565/0.582) and below logistic regression (0.638/0.636). For LA, AUC is 0.581 and the interval includes chance. The top weightages match LightGBM.

## Population density, housing density and public transport (exploratory, amendment A6)

[results/env_only/density_transit/summary.md](results/env_only/density_transit/summary.md): adding the four factors to the environment-only set (E19) raised Chicago AUC for NYC-trained models from 0.638 to 0.667 (logistic), 0.565 to 0.625 (LightGBM) and 0.583 to 0.638 (XGBoost). For LA, logistic AUC rose from 0.594 to 0.662 (95% CI 0.542–0.758). The four factors alone (E4) gave AUC 0.62–0.65 in Chicago. Population density and transit service frequency took 8–12% of the boosted-tree gain each. No paired test of E19 against E15 was run, and this is the sixth exploratory variant evaluated on the same Chicago 2025 test year.

## Chicago-trained vs NYC-trained, teammate XGBoost method (exploratory, amendment A7)

[results/home_vs_nyc/summary.md](results/home_vs_nyc/summary.md) re-runs the `draft/xgboost_model` Chicago XGBoost method on the corrected Restart 7 Chicago data, next to NYC-trained models, on the same 212 Chicago 2025 ATMs.

* The teammate's environment-only result replicates: AUC 0.705 and AP 0.577 with 107 environment variables (0.706 and 0.582 on Restart 6 data). On corrected labels, adding environment to past crime gives no change (AUC 0.773 to 0.781, AP 0.665 to 0.670) rather than the earlier −0.047.
* Past crime transfers fully: logistic trained on NYC gives AUC 0.793, trained on Chicago 0.804 (difference +0.010, 95% CI −0.003 to +0.024).
* Environment-only models do better when trained on Chicago (XGBoost E107: 0.705 vs 0.585 from NYC, +0.120 [+0.053, +0.199]). But 180 of 212 test ATMs are the same ATMs seen in Chicago training. With nearby training ATMs purged, the advantage disappears (0.492). The purged design also shrinks and unbalances training, so it is a lower bound.
* From NYC, the compact E19 set transfers better than the 107 variables (logistic AUC 0.667 vs 0.636; XGBoost 0.633 vs 0.585).

## Amendments (made before any outcome linkage)

[amendments.md](amendments.md): A1 switched to ohsome v2 / the OSM history API after v1 returned
HTTP 403. A2 withdrew the licence-based variant because NY State Liquor Authority dates cannot
reconstruct 2023/2024 licence status.

## Files

* [protocol.md](protocol.md), [amendments.md](amendments.md)
* `results/`: [contrasts.csv](results/contrasts.csv) (every comparison),
  [metrics.csv](results/metrics.csv), [metrics_by_city.csv](results/metrics_by_city.csv),
  [predictions.csv](results/predictions.csv), [importance.csv](results/importance.csv),
  [tuning.csv](results/tuning.csv), [status.json](results/status.json),
  [features_r9.csv](results/features_r9.csv), [feature_coverage.csv](results/feature_coverage.csv)
* `data/raw/` with [manifest.csv](data/raw/manifest.csv) (SHA-256 of every raw file)

## Reproduce

```bash
python -m venv .venv9 && .venv9/bin/pip install -r research_steps/09_situational_factors_nyc_to_chicago/requirements.txt
.venv9/bin/python -m unittest discover -s research_steps/09_situational_factors_nyc_to_chicago/tests -v
.venv9/bin/python -I research_steps/09_situational_factors_nyc_to_chicago/scripts/acquire.py        # skips cached files; OSM needs research_steps/06_nyc_chicago_la_openstreetmap_panel/apikey.txt
.venv9/bin/python -I research_steps/09_situational_factors_nyc_to_chicago/scripts/build_features.py
.venv9/bin/python -I research_steps/09_situational_factors_nyc_to_chicago/scripts/evaluate.py
```

OSM © OpenStreetMap contributors, ODbL. 311 and licence data from the NYC, Chicago, LA and
New York State open-data portals.
