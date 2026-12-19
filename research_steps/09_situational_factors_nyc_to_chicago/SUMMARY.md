# Step 09 summary: situational factors, New York City → Chicago

**In one sentence:** a model trained on New York City with 15 new situational
factors (lighting, bars, liquor stores, late-night places, police stations,
highways, branch hours, ATM age) did *worse* on Chicago than prior crime alone;
the follow-up analyses showed that environment alone carries a weak signal, and
that prior crime transfers between cities almost perfectly.

[Back to the overall summary](../../SUMMARY.md)

## Question

Do situational factors around an ATM predict nearby crime beyond prior crime
when a model trained in one city is applied to another?

## What was done

1. Wrote and committed the study rules before seeing any result
   ([protocol.md](protocol.md)); the main test was run once.
2. Used step 07's core set (1,790 site-years).
3. Built 15 new factors, all measured before the outcome year:

   | Factor | Measured as | Source |
   |---|---|---|
   | Lighting | 311 street-light complaints within 100 m | city 311 data |
   | Bars, liquor stores | count within 250 m and nearest distance | OpenStreetMap |
   | Night-time activity | late-night and 24/7 places within 250 m; distance to rail | OpenStreetMap |
   | Police station | distance to nearest | OpenStreetMap |
   | Highway | distance to nearest | OpenStreetMap |
   | Branch hours | hours listed, open weekends, open late | OpenStreetMap |
   | ATM / branch age | years since first mapped; FDIC branch age | OSM history, FDIC |

   Cash-loading schedules are not public and could not be used.
4. **Main design:** train on New York City 2024, test on Chicago 2025 (Los Angeles
   2025 as a second test). Logistic regression and LightGBM.
5. **Follow-up analyses** (exploratory, recorded in [amendments.md](amendments.md)):
   - feature weightage, and adding 10% of Chicago 2024 data to the training set;
   - environment-only models without any prior-crime input (logistic, LightGBM,
     XGBoost);
   - adding population density, housing density and public transport;
   - Chicago-trained vs NYC-trained models, using the teammate's XGBoost method;
   - ranked 2025 risk lists for each city.

## Main result (Chicago 2025, 212 ATMs, 87 with crime)

| Model | Average precision | Change vs prior crime |
|---|---:|---|
| Prior crime only, logistic | **0.764** | — |
| + 15 factors, logistic | 0.712 | −0.052 |
| + 15 factors, LightGBM | 0.731 | −0.033 |
| + 15 factors + deposits, logistic | 0.700 | −0.064 |

New York City → Los Angeles was worse: 0.680 vs 0.781. Adding Chicago 2024
data to training did not help (0.751 vs 0.768).

## Follow-up results

- **Weightage:** prior crime carries about 40% of the LightGBM weightage.
  Distance to rail, late-night places, liquor-store distance and ATM age come
  next. Lighting, bar counts and branch hours carry under 1% each. With 10% of
  Chicago data added, the factor model beat prior crime in 0 of 20 draws.
- **Environment only (no prior crime):** NYC-trained logistic regression gives
  Chicago AUC 0.638 and AP 0.550 against chance 0.410, a weak but real signal.
  LightGBM (0.565) and XGBoost (0.583) do less well.
- **Adding density and transit:** Chicago AUC rises to 0.667 (logistic), 0.625
  (LightGBM) and 0.638 (XGBoost). Los Angeles logistic rises to 0.662.
  Population density and transit frequency take 8–12% of the weightage each.
- **Chicago-trained vs NYC-trained:**
  - Prior crime transfers fully: logistic AUC 0.793 trained on NYC, 0.804 trained
    on Chicago.
  - Environment-only models look better when trained on Chicago (XGBoost AUC
    0.705 vs 0.585), but 180 of the 212 test ATMs are the same ATMs seen in
    training. When nearby training ATMs are removed, the advantage disappears
    (0.492).
  - The teammate's earlier finding that environment *hurt* Chicago (−0.047 AP)
    becomes no change on the corrected data (0.665 → 0.670).
- **Ranked lists:** among the 10% of ATMs the prior-crime model ranked
  riskiest, all 21 in Chicago, all 11 in Los Angeles and 59 of 61 in New York
  City had a robbery or burglary within 50 m in 2025.
- **ATM-coded crime:** the new factors raised pooled AP from 0.188 to 0.248,
  mostly in New York City, but this did not carry over to Chicago.

## Why the main test probably failed

- Prior crime already captures most of what these place factors measure.
- The cities differ: 63% of NYC 2024 sites had crime vs 41% of Chicago 2025 sites.
- Small test sets (212 Chicago, 112 Los Angeles), so intervals are wide.
- Several measures are rough stand-ins: OSM undercounts liquor stores outside
  NYC, 311 calls reflect reporting habits, and branch hours are tagged for half
  of NYC sites but only 7–22% in Chicago.

## Read more

- [README.md](README.md): full results and reproduction
- [results/weightage/summary.md](results/weightage/summary.md)
- [results/env_only/summary.md](results/env_only/summary.md),
  [xgboost](results/env_only/xgboost/summary.md),
  [density and transit](results/env_only/density_transit/summary.md)
- [results/home_vs_nyc/summary.md](results/home_vs_nyc/summary.md)
- [results/ranked_2025/summary.md](results/ranked_2025/summary.md)
