# Step 08 summary: ATM-specific attributes and bank deposits (New York City, Chicago, Los Angeles)

**In one sentence:** of eight attributes of the ATM site itself, the deposits
held by a bank branch within 50 m predicted crime that police coded as happening
*at an ATM*, beyond prior crime, in both New York City and Chicago, and the
result held in 2023 as well.

[Back to the overall summary](../../SUMMARY.md)

## Question

Do features of the ATM site itself, rather than of the neighbourhood, add
information beyond prior crime?

## What was done

1. Wrote down eight candidate attributes and the rules for accepting one
   ([attribute_search/protocol.md](attribute_search/protocol.md)) before linking
   any outcomes. All were measured before the outcome year:
   standalone ATM, drive-through, open 24/7, deposits of an FDIC bank branch
   within 50 m, branch present within 50 m (yes/no), large-bank brand, ATM
   density within 500 m, and branch age.
2. Added each one to step 07's baseline (prior-year crime within 50 m and
   200–500 m), using step 07's model code unchanged.
3. Used two outcomes:
   - the main outcome: robbery or burglary within 50 m (3 cities, 935 test sites);
   - a new one: any incident police coded as happening at an ATM, within 100 m
     (New York City and Chicago only, 823 test sites, 137 with crime). Los Angeles
     was left out because its 2025 coordinates are rounded to about 1 km.
4. Afterwards ran extra checks: dose-response, odds ratios, a 2023 replication,
   stress tests and a falsification test against the main outcome.

## Results

- **Branch deposits passed every rule** for ATM-coded crime: AP gain **+0.038**
  (95% interval +0.009 to +0.069); AP 0.188 → 0.226, ROC-AUC 0.577 → 0.660.
  It helped in both New York City (+0.029) and Chicago (+0.045). Branch presence
  (yes/no) also passed (+0.027).
- **Dose-response:** ATM-coded crime rose steadily from 7.9% (no branch) to
  35.0% (top fifth of deposits), while general nearby crime stayed flat.
- **Odds ratio per standard deviation of log deposits:** 1.52 (2024), 1.97
  (2025) and 1.74 in the separate 2023 data.
- **Falsification:** deposits did *not* predict the general robbery/burglary
  outcome (−0.019 AP), so the signal is specific to crime at ATMs rather than to
  high-crime blocks.
- The other six attributes did not pass.

## Limits

- Exploratory: the 2024/2025 years had been looked at before.
- Whether police code an incident as "at an ATM" may depend on whether the ATM is
  inside a bank.
- Deposits stand in for customer traffic; they are not a transaction count.
- With prior ATM-coded crime added to the baseline, the interval widened to
  include zero.

## What came next

Step 09 tested a wider set of situational factors (lighting, bars, liquor stores,
late-night places, police stations and more), training on New York City and
testing on Chicago.

## Read more

- [attribute_search/README.md](attribute_search/README.md): full tables and reproduction
- [attribute_search/results_frozen.csv](attribute_search/results_frozen.csv),
  [dose_response.csv](attribute_search/dose_response.csv),
  [robustness.csv](attribute_search/robustness.csv)
