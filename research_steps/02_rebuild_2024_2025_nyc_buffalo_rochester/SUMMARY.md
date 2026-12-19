# Step 02 summary: rebuild for 2024–2025 (New York City, Buffalo, Rochester)

**In one sentence:** this step rebuilt the data so that both 2024 and 2025 were
complete years, trained on 2024 and tested on 2025, and again found that
environmental features did not reliably improve on surrounding crime.

[Back to the overall summary](../../SUMMARY.md)

## Question

With two full years of data, does adding environmental information predict
next-year crime near ATMs better than the surrounding area's crime level, and
does data from other cities help when local data are limited?

## What was done

1. **Defined the outcome:** at least one police-recorded robbery or burglary
   within 50 m of the ATM in the year (25 m and 100 m also tested).
2. **Rebuilt ATM membership for each year** from 14 monthly ATM-list snapshots.
   ATM coordinates shifted during 2024, so requiring identical coordinates all
   year left no 2024 sites at all. The rule used instead: keep an address that
   appears in every monthly snapshot, as long as its coordinates stay within
   50 m of the previous December's position.
3. **Background crime:** previous-year robbery/burglary 200–500 m from the ATM,
   counting only reports made before the prediction year.
4. **Environmental features:** 13 variables from the 2018–2022 American Community
   Survey and the EPA Smart Location Database (density, income, unemployment,
   jobs and retail, roads, transit, job access, nearby ATMs).
5. **Models:** background-only logistic regression; logistic regression with
   environment added; boosted trees with environment added. Trained on 2024,
   tested on 2025, with training sites within 1,500 m of test sites removed.
6. **Checks:** 25 m and 100 m outcomes, nearest-ATM-only assignment, background
   without the report-date filter, and excluding Buffalo.
7. **City transfer:** same matched design as step 01, 20 seeds.

## Data

| City | ATM sites 2024 | with nearby crime | ATM sites 2025 | with nearby crime |
|---|---:|---:|---:|---:|
| New York City | 1,129 | 662 | 1,160 | 652 |
| Buffalo | 48 | 16 | 50 | 14 |
| Rochester | 24 | 6 | 31 | 8 |
| **Total** | **1,201** | **684** | **1,241** | **674** |

## Results

| Model (2025 test, 50 m) | Average precision | ROC-AUC | Brier |
|---|---:|---:|---:|
| Background crime only | 0.7195 | 0.7242 | 0.2112 |
| + environment, logistic | 0.7414 | 0.7169 | 0.2128 |
| + environment, boosted trees | 0.6886 | 0.6911 | 0.2210 |

- The logistic gain was +0.0219 AP, with a 95% interval of −0.0176 to +0.0499,
  so it did not meet the rule of a gain of at least 0.01 with an interval
  entirely above zero.
- The checks did not show a consistent advantage for environmental models.
- New York City dominates the test (1,160 of 1,241 sites); Buffalo and Rochester
  results were weak and unstable.
- City transfer was mixed: outside-city data helped or hurt depending on city,
  model and amount of local data (7,380 evaluations, 7,155 unique fits).

## What came next

Step 03 kept the same panel and tested a different kind of neighbourhood
information: housing characteristics.

## Read more

- [progress_note.md](progress_note.md): full written account of this step
- [README.md](README.md): files and reproduction
- [Model comparison](results/phase4/README.md)
- [City transfer](results/phase5/README.md)
