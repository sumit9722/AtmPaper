# Step 07 summary: data corrections and environment test (New York City, Chicago, Los Angeles)

**In one sentence:** this step fixed the problems found in a review of the
earlier work, built a stricter core set of reliably located ATMs, and found that
19 environmental predictors did not improve on prior crime.

[Back to the overall summary](../../SUMMARY.md)

## Question

After correcting the data, do environmental features add anything once
prior-year crime near the ATM is already in the model?

## What was done

1. **Review of earlier work** ([PAPER_REVIEW.md](PAPER_REVIEW.md)). Main points:
   - the step 04 gain came from prior local crime, so the fair test for
     environment is *prior crime + environment* vs *prior crime*;
   - many Chicago ATM positions were building centroids, too imprecise for 50 m;
   - vehicle burglary was counted differently across cities;
   - the expanded feature set had duplicate columns and variables that
     identified the city.
2. **Corrections**, starting from step 06's verified files (no new downloads):
   - removed 9,192 vehicle-burglary cases from outcomes and prior crime in all
     cities;
   - defined a **core set** that drops building centroids, unresolved nearby
     duplicates, ATMs whose coordinates moved more than 10 m, and sites whose
     background area was cut off by a city boundary;
   - one common crime baseline for all three cities;
   - a primary feature set of 2 crime predictors + 19 environmental predictors,
     and a 107-predictor exploratory set after removing duplicates and city
     identifiers.
3. **Model test:** trained on 2024, tested on 2025, with 1,500 m spatial purging.
   Logistic regression with prior crime only (M0) vs prior crime + 19
   environmental predictors (M1), with boosted-tree versions alongside.

## Data (core set)

| City | Year | Site-years | With crime within 50 m |
|---|---|---:|---:|
| New York City | 2024 | 557 | 350 |
| New York City | 2025 | 611 | 345 |
| Chicago | 2024 | 190 | 111 |
| Chicago | 2025 | 212 | 87 |
| Los Angeles | 2024 | 108 | 37 |
| Los Angeles | 2025 | 112 | 37 |

Core set: **1,790 site-years** (962 distinct OSM objects). Full corrected panel:
2,731 site-years.

## Results (2025 test, 935 sites)

| Model | Average precision | ROC-AUC | Brier |
|---|---:|---:|---:|
| Prior crime only, logistic | 0.8042 | 0.7936 | 0.1929 |
| + 19 environmental, logistic | 0.7954 | 0.7994 | 0.1884 |
| Prior crime only, boosted trees | 0.7849 | 0.7871 | 0.1925 |
| + 19 environmental, boosted trees | 0.7737 | 0.7897 | 0.1911 |

Gain from environment: **−0.0088 AP** (95% interval −0.0286 to +0.0125), so it
failed the improvement rule. By city, Chicago was about level (0.765 → 0.766)
and Los Angeles fell (0.785 → 0.748).

## What came next

Since neighbourhood environment did not help, step 08 looked at features of the
ATM site itself.

## Read more

- [README.md](README.md): overview and file links
- [PAPER_REVIEW.md](PAPER_REVIEW.md): the review that drove the corrections
- [Model results](phase4/README.md)
- [Data corrections report](reports/phase_1_2_3_report.md)
