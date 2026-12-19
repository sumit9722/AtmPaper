# Step 03 summary: housing context features (New York City, Buffalo, Rochester)

**In one sentence:** this step added eight census housing measures to the
step 02 panel and found that they did not improve prediction over prior-year
surrounding crime.

[Back to the overall summary](../../SUMMARY.md)

## Question

Do housing characteristics of the neighbourhood (vacancy, renting, crowding and
so on) help predict next-year crime near ATMs?

## What was done

1. Reused the same 2024 and 2025 ATM panels as step 02 (1,201 and 1,241
   site-years).
2. Downloaded eight housing tables from the 2018–2022 American Community Survey
   for 8,217 block groups in seven counties: vacancy, renter occupancy,
   multifamily housing, crowding, households without a vehicle, median gross
   rent, housing age and recent moves.
3. Matched every one of the 2,442 site-years to its census block group. Median
   rent was missing for 268 rows (11.0%); missing values were filled in using
   training data only.
4. Compared three models, trained on 2024 and tested on 2025 with the
   1,500 m spatial separation:
   - logistic regression with prior-year surrounding crime only;
   - logistic regression with crime plus the eight housing measures;
   - boosted trees with the same nine inputs.
5. Ran the matched city-transfer experiments again (20 seeds).

## Results

| Model | Average precision | Change vs crime only [95% interval] |
|---|---:|---|
| Crime only | 0.7195 | — |
| Crime + housing, logistic | 0.7071 | −0.0124 [−0.0492, +0.0180] |
| Crime + housing, boosted trees | 0.7001 | −0.0193 [−0.0723, +0.0256] |

- Neither housing model met the improvement rule.
- City transfer: of the 18 source/fraction/model combinations per city, the
  average matched benefit was positive in 11 for New York City, 5 for Buffalo
  and 14 for Rochester, and negative in the rest.
- All 7,380 evaluations and 7,155 unique fits passed validation.

## What came next

Step 04 let the training data choose the single most useful extra predictor
from housing, environmental and crime variables, to see what actually adds
information.

## Read more

- [progress_note.md](progress_note.md): bullet-point account of this step
- [README.md](README.md): files and reproduction
- [Model comparison results](results/phase4/docs/03_results.md)
- [City transfer results](results/phase5/docs/03_results.md)
