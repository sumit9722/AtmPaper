# Overall summary: crime near ATM sites in five US cities

This page explains the whole study in one place: what was asked, how the work
went from step to step, and what the evidence supports now. Each step has its own
summary with more detail; the links are given throughout and in the table at the
end.

## The question

Do characteristics of an ATM and its surroundings help predict robbery and
burglary recorded near that ATM in the **following** year? And does a model built
in one city still work in another?

The outcome throughout is whether at least one police-recorded robbery or burglary
happened within 50 m of the ATM during a calendar year. This measures crime
**near** an ATM site. It does not confirm that the ATM or its user was the target.
One "site-year" is one ATM location observed for one full year.

Models are trained on an earlier year (usually 2024) and tested on a later one
(usually 2025). Training sites close to test sites are removed (1,500 m) so that
neighbouring locations cannot leak information. Performance is reported mainly as
**average precision (AP)**, which measures how well a model ranks the sites that
turned out to have crime ahead of those that did not. A model that guesses at
random gets an AP equal to the share of sites with crime. **ROC-AUC** is also
reported, where 0.5 is random.

## How the study developed

### Steps 01–04: three New York State cities, official ATM list

- **[Step 01](research_steps/01_first_build_nyc_buffalo_rochester/SUMMARY.md)**
  set up everything: the New York State ATM list combined with police records for
  New York City, Buffalo and Rochester; environmental features (demographics, jobs,
  roads, transit, ATM density); prediction models and city-transfer experiments.
  Environment raised AP from 0.719 to 0.744, but the gain was not reliable.
- **[Step 02](research_steps/02_rebuild_2024_2025_nyc_buffalo_rochester/SUMMARY.md)**
  rebuilt the data so 2024 and 2025 were both full years (1,201 and 1,241
  site-years), allowing a clean train-on-2024 / test-on-2025 design. Environment
  gave +0.022 AP with an interval crossing zero; city transfer helped in some
  settings and hurt in others.
- **[Step 03](research_steps/03_housing_context_features/SUMMARY.md)** added eight
  census housing measures (vacancy, renting, crowding, rent, etc.). They slightly
  lowered AP (0.7195 → 0.7071).
- **[Step 04](research_steps/04_prior_crime_benchmark_and_city_transfer/SUMMARY.md)**
  let the training data choose the single most useful extra variable. It chose
  **prior-year crime within 50 m of the ATM**, which raised AP from 0.720 to 0.825
  (interval +0.065 to +0.134). This is crime persistence, not an environmental
  effect, but it became the benchmark every later model had to beat. With this
  predictor, 9 of 54 city-transfer comparisons showed a supported gain.

### Steps 05–07: three large cities, OpenStreetMap ATMs

- **[Step 05](research_steps/05_longest_atm_snapshot_period_2023_2026/SUMMARY.md)**
  recovered the longest continuous run of ATM-list snapshots (36 months,
  Feb 2023 – Jan 2026) and fresh crime data. This was data only, with no models:
  2,442 full-year site-years plus a partial 2023.
- **[Step 06](research_steps/06_nyc_chicago_la_openstreetmap_panel/SUMMARY.md)**
  moved to New York City, Chicago and Los Angeles. No official ATM list exists
  outside New York, so ATMs came from historical OpenStreetMap snapshots
  (2,731 full-year site-years). Two environmental feature sets were built. A first
  Chicago-only XGBoost model found that environment made predictions worse
  (−0.047 AP).
- **[Step 07](research_steps/07_data_corrections_and_environment_test/SUMMARY.md)**
  applied a review of all earlier work. It removed vehicle burglaries consistently
  (9,192 cases), dropped ATMs whose location was only a building centroid or had
  moved, and defined a **core set of 1,790 reliably located site-years**. It then
  ran the fair test the review asked for: prior crime vs prior crime plus 19
  environmental predictors. Environment did not help (0.804 → 0.795 AP).

### Steps 08–09: what else could add information?

- **[Step 08](research_steps/08_atm_specific_attributes_bank_deposits/SUMMARY.md)**
  tested eight features of the ATM site itself. One passed every rule: the
  **deposits of a bank branch within 50 m** predicted crime that police coded as
  happening *at an ATM* (AP +0.038, interval +0.009 to +0.069), in both New York
  City and Chicago, and again in 2023. ATM-coded crime rose from 7.9% at sites with
  no branch to 35% at sites next to the largest branches. Deposits did **not**
  predict general nearby crime, which suggests the signal is specific to ATMs
  rather than to busy, high-crime blocks.
- **[Step 09](research_steps/09_situational_factors_nyc_to_chicago/SUMMARY.md)**
  trained on New York City and tested on Chicago with 15 situational factors
  (street-light complaints, bars, liquor stores, late-night places, police
  stations, highways, branch hours, ATM age). The main test failed: AP 0.712–0.731
  vs 0.764 for prior crime alone. Follow-up analyses found:
  - environment alone, with no crime history, has a weak but real signal in
    Chicago (AUC about 0.64–0.67 against 0.50 for chance);
  - adding population density and public transport helped those environment-only
    models;
  - prior crime transfers almost perfectly: a New York City model ranks Chicago
    ATMs about as well as a Chicago-trained one (AUC 0.793 vs 0.804);
  - the 10% of ATMs ranked riskiest by prior crime nearly all had crime in 2025
    (all 21 in Chicago, all 11 in Los Angeles, 59 of 61 in New York City).

## What the evidence supports now

1. **Prior crime at the same spot is by far the strongest predictor** of next-year
   robbery/burglary near an ATM, and it carries over between cities. This was
   true in every step from 04 onward.
2. **Neighbourhood environment does not reliably add to prior crime.** This was
   tested with general environmental features (steps 01, 02, 07), housing
   (step 03) and situational factors (step 09), and every result was unclear or
   negative.
3. **Without crime history, environment does carry some information.**
   Environment-only models beat chance in Chicago (step 09), with density and
   transit among the more useful factors. This could matter where no crime
   history is available, such as for a new ATM location.
4. **ATM-specific crime behaves differently.** For crime police code as happening
   at the ATM, bank-branch deposits add information beyond prior crime (step 08).
   This is the only feature in the study that did so and also passed a
   falsification check.
5. **City transfer depends on what is transferred.** Crime-history models move
   between cities well; environment-based models move poorly, because cities
   differ in layout, base crime rates and data quality.

## Main limits that apply throughout

- The outcome is crime near the ATM's recorded coordinates, not a confirmed
  ATM attack.
- Being on a monthly list or in OpenStreetMap does not prove an ATM was operating.
- Chicago and Los Angeles publish crime locations at block level, and Los Angeles
  2025 coordinates are rounded to about 1 km, which limits small-radius work.
- The 2024 and 2025 outcomes were examined many times across steps, so all
  results are exploratory. A firm claim would need a later, untouched year.
- Chicago and Los Angeles test sets are small (212 and 112 ATMs), so intervals
  are wide.

## Step summaries at a glance

| Step | Cities | Main finding | Summary |
|---|---|---|---|
| 01 | NYC, Buffalo, Rochester | Environment +0.025 AP, not reliable | [01](research_steps/01_first_build_nyc_buffalo_rochester/SUMMARY.md) |
| 02 | NYC, Buffalo, Rochester | Clean 2024 → 2025 design; environment not reliable | [02](research_steps/02_rebuild_2024_2025_nyc_buffalo_rochester/SUMMARY.md) |
| 03 | NYC, Buffalo, Rochester | Housing measures do not help | [03](research_steps/03_housing_context_features/SUMMARY.md) |
| 04 | NYC, Buffalo, Rochester | Prior crime within 50 m: AP 0.720 → 0.825 | [04](research_steps/04_prior_crime_benchmark_and_city_transfer/SUMMARY.md) |
| 05 | NYC, Buffalo, Rochester | Longest ATM history rebuilt (data only) | [05](research_steps/05_longest_atm_snapshot_period_2023_2026/SUMMARY.md) |
| 06 | NYC, Chicago, LA | OpenStreetMap panel; first Chicago model | [06](research_steps/06_nyc_chicago_la_openstreetmap_panel/SUMMARY.md) |
| 07 | NYC, Chicago, LA | Data corrected; environment adds nothing to prior crime | [07](research_steps/07_data_corrections_and_environment_test/SUMMARY.md) |
| 08 | NYC, Chicago, LA (ATM-coded crime: NYC, Chicago) | Branch deposits predict ATM-coded crime | [08](research_steps/08_atm_specific_attributes_bank_deposits/SUMMARY.md) |
| 09 | NYC → Chicago, LA | Situational factors fail; prior crime transfers | [09](research_steps/09_situational_factors_nyc_to_chicago/SUMMARY.md) |

The [README](README.md) explains the folder layout, data sources and how to
reproduce each step. The IEEE paper draft in [paper/](paper/) is based mainly on
step 09.
