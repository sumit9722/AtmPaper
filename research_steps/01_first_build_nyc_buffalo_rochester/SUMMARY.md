# Step 01 summary: first build (New York City, Buffalo, Rochester)

**In one sentence:** this step set up the whole study (data sources, outcome,
features, models and city-transfer tests) and found that environmental features
gave a small, uncertain improvement over surrounding crime alone.

[Back to the overall summary](../../SUMMARY.md)

## Question

Can characteristics of an ATM's surroundings help predict robbery and burglary
recorded near that ATM, and does a model built in one city help in another?

## What was done

1. **Study definition.** Wrote the study specification, a crime codebook (which
   police offence codes count as robbery or burglary), a register of data sources
   and rules for deciding when an ATM existed historically.
2. **ATM and crime panel.** Combined the New York State Department of Financial
   Services ATM list (monthly snapshots) with police records from the three cities.
   Rebuilt when each ATM was listed, linked robbery/burglary within 25, 50 and
   100 m of each ATM, and computed prior-year crime in the surrounding area.
3. **Environmental features.** Built the same features for all three cities:
   demographics, employment, roads, transit, job accessibility and nearby ATM
   density (14 main predictors and 3 extra ones for sensitivity checks).
4. **Prediction models.** Compared models with and without environmental
   features, first within the same year and then training on 2024 and testing
   on 2025.
5. **City transfer.** Trained on one city, on the other two cities pooled, or on
   those plus 10% / 25% of local data, and compared each against a local-only
   model trained on exactly the same local sample, repeated over 20 random seeds.

## Data

- 2,233 historical ATM sites; 1,192 sites present for the full year 2025.
- 1,201 sites in 2024 used for training in the 2024 → 2025 test.

## Results

- Average precision (AP) rose from **0.719** (surrounding crime only) to
  **0.744** (adding environmental features), but the 95% interval for the gain
  included zero, so the improvement was not reliable.
- Transfer between cities was mixed: some settings helped Buffalo and Rochester,
  others made them worse. No general transfer benefit was shown
  (7,380 model evaluations, 7,107 unique fits, 586,464 held-out predictions).

## Limits noted at the time

- The outcome is crime *near* an ATM site, not a confirmed attack on the ATM.
- Buffalo crime coordinates are coarse; road context used proxy measures;
  distance to police stations was left out because no comparable historical source
  was found.
- The 2025 outcomes had been looked at during development, so this was not an
  untouched test.

## What came next

Step 02 rebuilt the ATM panels so that both 2024 and 2025 had full-year data,
allowing a cleaner train-on-2024 / test-on-2025 design.

## Read more

- [PROGRESS_SUMMARY.md](PROGRESS_SUMMARY.md): status table written at the time
- [Data build report](reports/phase_1_2_report.md): how the panel was built
- [Environmental features](results/phase3/README.md)
- [Model comparison](results/phase4/CURRENT_STATUS.md)
- [City transfer](results/phase5/README.md)
