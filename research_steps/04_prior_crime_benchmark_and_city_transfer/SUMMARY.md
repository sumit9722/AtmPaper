# Step 04 summary: prior-crime benchmark and city transfer (New York City, Buffalo, Rochester)

**In one sentence:** when the training data were allowed to pick one extra
predictor, they chose prior-year crime within 50 m of the ATM, which raised
average precision from 0.720 to 0.825; this became the benchmark that all later
steps had to beat.

[Back to the overall summary](../../SUMMARY.md)

## Question

Which single additional variable (housing, environmental or crime) best improves
prediction beyond surrounding crime, and once a strong predictor is in place,
does training on other cities help when local data are limited?

## What was done

1. Used the step 02 and step 03 panels (1,201 sites in 2024, 1,241 in 2025).
2. Offered 27 candidate additions to the background-crime model. Using 2024
   training data only, the procedure picked the one that most improved
   performance.
3. **Prior-year robbery/burglary within 50 m** (log-transformed, counting only
   reports made before the prediction year) was chosen in all five spatial
   training folds.
4. Compared three models on 2025: background crime only (M0); background plus
   the chosen variable, logistic (M1); and the same inputs with shallow boosted
   trees (M2).
5. Re-ran the city-transfer experiments with a stricter rule: a comparison
   counts as supported only if the AP gain is at least 0.01, the spatial interval
   is above zero, and a Holm-corrected p-value is below 0.05.

## Results

| Model | Average precision | ROC-AUC | Brier |
|---|---:|---:|---:|
| M0 background crime only | 0.7195 | 0.7242 | 0.2112 |
| M1 + prior crime within 50 m | 0.8254 | 0.7919 | 0.1868 |
| M2 boosted trees, same inputs | 0.8124 | 0.7748 | 0.1917 |

- Gain of M1 over M0: **+0.1059 AP**, 95% interval **+0.0652 to +0.1336**.
- City transfer: **9 of 54** comparisons met the support rule. Examples:
  Rochester data helped New York City by +0.016 to +0.032 AP; New York City data
  helped Buffalo by about +0.40 AP at 10% and 25% local data.

## How the result was read

- The gain measures crime persistence: places with crime last year tend to
  have crime again. It does not show a housing or environmental effect.
- The revised progress note treats this simple predictor as a benchmark for
  checking whether a model carries over between cities.
- A later review (step 07) pointed out that the large Buffalo gain partly came
  from the source data letting the selection procedure work at all, not purely
  from transferring the same model.

## What came next

Step 05 went back to the data and recovered the longest continuous run of ATM
list snapshots, to cover more years.

## Read more

- [progress_note_revised.md](progress_note_revised.md): written account framing
  prior crime as a transfer benchmark
- [progress_note.md](progress_note.md): the original written account
- [README.md](README.md): tables and reproduction
- [Model comparison results](results/phase4/docs/03_results.md)
- [City transfer results](results/phase5/docs/03_results.md)
