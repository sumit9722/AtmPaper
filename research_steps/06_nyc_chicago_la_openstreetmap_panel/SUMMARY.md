# Step 06 summary: New York City, Chicago and Los Angeles using OpenStreetMap

**In one sentence:** this step moved the study to three large cities, using
historical OpenStreetMap snapshots as the ATM source, built two environmental
feature sets, and included a first Chicago-only XGBoost model.

[Back to the overall summary](../../SUMMARY.md)

## Question

Can the study be extended beyond New York State, where no official ATM list
exists, and what data panel results?

## What was done

1. **ATM source:** historical OpenStreetMap (OSM) snapshots from 22 February 2023
   to 15 January 2026, via the HeiGIT ohsome service. ATMs and banks tagged with
   ATMs were tracked month by month.
2. **Crime:** police open-data records from New York City, Chicago and Los Angeles,
   linked to each ATM (527,429 crime-to-site links checked).
3. **Panels:** full-year 2024 and 2025 panels, a partial-2023 panel and a monthly
   panel. The earlier official New York list was kept as a separate reference,
   not mixed with OSM.
4. **Environmental features:** a 28-predictor set, and an expanded set from the
   EPA Smart Location Database.
5. **First Chicago-only model:** a teammate's XGBoost analysis
   (`analysis/chicago_xgboost/`), trained on Chicago 2024 and tested on
   Chicago 2025.

## Data

| City | 2024 full-year sites | 2025 full-year sites | 2023 partial sites |
|---|---:|---:|---:|
| New York City | 702 | 750 | 680 |
| Chicago | 443 | 482 | 441 |
| Los Angeles | 174 | 180 | 166 |

Total: **2,731 full-year site-years** and **1,287 partial-2023 site-periods**.

## Results

Chicago XGBoost (2025 test, 482 sites):

| Model | Average precision | ROC-AUC |
|---|---:|---:|
| Crime only | 0.7047 | 0.7548 |
| Environment only | 0.5817 | 0.7064 |
| Crime + environment | 0.6582 | 0.7481 |
| Chance (share with crime) | 0.4212 | 0.5000 |

Adding environment to crime changed AP by −0.0465 (95% interval −0.0873 to
−0.0035). The environmental variables most associated with crime were
residential and population density and transit service frequency.

## Limits noted

- OSM is an incomplete, volunteer-mapped sample; being mapped does not prove an
  ATM was operating.
- Chicago and Los Angeles publish crime locations at block level, which limits
  how precise a 50 m link can be.
- Chicago lacks original report dates; Los Angeles changed its reporting system.

## What came next

A review of steps 01–06 (in step 07) found several data problems. Step 07 fixed
them before any further modelling.

## Read more

- [README.md](README.md): overview and file links
- [Data build report](reports/phase_1_2_report.md)
- [Environmental features](results/phase3/README.md)
- [Expanded environmental features](results/phase3_environment_expanded/README.md)
- [Chicago XGBoost results](results/chicago_xgboost/README.md)
