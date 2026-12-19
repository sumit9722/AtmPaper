# Crime near ATM sites: New York, Chicago and Los Angeles

This repository holds a study of whether characteristics of an ATM's surroundings
help predict robbery and burglary recorded near that ATM in the following year,
and whether a model built in one city carries over to another.

The work was done in nine successive steps. Each step is kept complete in its own
folder, with its data, code, results and write-up, so every number reported can
be traced back to the step that produced it.

## Where to start

1. **[SUMMARY.md](SUMMARY.md)**: the whole study explained in one page, with links
   to a short summary of each step (`SUMMARY.md` in every step folder).
2. **[paper/](paper/)**: the current IEEE-format draft (`atm_crime_ieee.tex`) and the
   script that draws its figures from saved results.
3. **[research_steps/09_situational_factors_nyc_to_chicago/README.md](research_steps/09_situational_factors_nyc_to_chicago/README.md)**:
   the most recent analysis, on which the paper is based.
4. The table under [The nine steps](#the-nine-steps), for how the study got there.

## Folder layout

```
.
├── README.md                 this guide
├── SUMMARY.md                overall summary of the study, linking each step's summary
├── paper/                    IEEE paper draft, figure script, figures, original template
├── research_steps/           the nine steps, in order (details below)
│   ├── 01_first_build_nyc_buffalo_rochester/
│   ├── 02_rebuild_2024_2025_nyc_buffalo_rochester/
│   ├── 03_housing_context_features/
│   ├── 04_prior_crime_benchmark_and_city_transfer/
│   ├── 05_longest_atm_snapshot_period_2023_2026/
│   ├── 06_nyc_chicago_la_openstreetmap_panel/
│   ├── 07_data_corrections_and_environment_test/
│   ├── 08_atm_specific_attributes_bank_deposits/
│   └── 09_situational_factors_nyc_to_chicago/
├── docs/
│   ├── planning/             the two planning documents the study design follows (PDF)
│   ├── archive/              the repository's previous front page, kept unchanged
│   └── folder_name_history.md  old working folder names → new names
└── tools/                    helper that splits/restores files over 100 MB (see below)
```

### Inside each step

Most steps use the same layout:

| Folder | Contents |
| --- | --- |
| `protocol/` or `protocol.md` | The study rules for that step, written before results were computed |
| `data/raw/` | Downloads exactly as received (police records, ATM lists, census tables, map data) |
| `data/processed/` | Cleaned tables built from the raw data: ATM site lists, ATM-by-year panels, crime-to-ATM links, data dictionaries |
| `scripts/` | Code that downloads, builds, models and validates, in the order given by the step's `README.md` or `reports/reproduce.md` |
| `results/` | Model outputs, metrics, figures and their write-ups |
| `reports/` | Execution reports, validation output, maps and reproduction instructions |
| `SUMMARY.md` | Short summary of what the step did, what it found and what came next |
| `progress_note*.md` | Longer progress notes written at the time (steps 02–04) |

Files named `*manifest*.csv`, `*.sha256` or `validation.json` record SHA-256
fingerprints of inputs and outputs, so anyone can confirm a file is unchanged
since it was produced.

## The nine steps

"Site-year" means one ATM location observed for one full calendar year. The main
outcome throughout is whether at least one robbery or burglary was recorded within
50 m of the ATM in that year. Prediction quality is reported as average precision
(AP) and ROC-AUC on a later year than the one used for training.

| Step folder | Cities | Years | What was done | Main figures |
| --- | --- | --- | --- | --- |
| **01** first build | New York City, Buffalo, Rochester | 2025 (2024 background) | Defined the study. Combined the New York State bank-regulator ATM list with police records. Linked robbery/burglary within 25/50/100 m. Built environmental features (demographics, jobs, roads, transit, ATM density). Ran prediction and city-transfer models. | 2,233 historical sites; 1,192 full-year 2025 sites. Pooled AP 0.719 without, 0.744 with environmental features. |
| **02** rebuild 2024–2025 | New York City, Buffalo, Rochester | 2024–2025 | Rebuilt the ATM panels for two full years, so models train on 2024 and test on 2025. Repeated feature building, prediction and transfer experiments. | 7,380 transfer evaluations over 20 random seeds. |
| **03** housing context | New York City, Buffalo, Rochester | 2024–2025 | Added eight census housing measures (2018–2022 American Community Survey) to the same panel. | 1,201 site-years (2024), 1,241 (2025). |
| **04** prior-crime benchmark and city transfer | New York City, Buffalo, Rochester | 2024–2025 | Let training data choose one extra predictor. Prior-year crime within 50 m was chosen. Tested transfer between cities. | AP 0.720 (background crime only) → 0.825 (adding prior-year crime within 50 m). 9 of 54 transfer comparisons met the stated support rule. |
| **05** longest ATM snapshot period | New York City, Buffalo, Rochester | Feb 2023 – Jan 2026 | Used the longest continuous run of monthly ATM-list snapshots that could be recovered (36 snapshots) and fresh crime extracts. Data building only, no models. | 2,442 full-year site-years (2024–2025) plus 1,271 partial-2023 rows. |
| **06** NYC, Chicago, LA (OpenStreetMap) | New York City, Chicago, Los Angeles | 2023–2025 | Moved to three large cities, using historical OpenStreetMap snapshots as the ATM source because no regulator list exists outside New York. Built a 28-predictor environmental set and an expanded set from the EPA Smart Location Database. A first Chicago-only XGBoost model is in `analysis/chicago_xgboost/`. | 2,731 full-year site-years; 1,287 partial-2023 rows; 527,429 crime-to-site links checked. |
| **07** data corrections and environment test | New York City, Chicago, Los Angeles | 2024–2025 | Applied a review of the earlier work (`PAPER_REVIEW.md`). Made vehicle-burglary handling consistent across cities. Defined a stricter core set of reliably located ATMs. Tested 19 environmental predictors on top of prior crime. | Core set 1,790 site-years; 9,192 vehicle-burglary cases removed. AP 0.804 (prior crime) vs 0.795 (prior crime + 19 environmental predictors). |
| **08** ATM-specific attributes (bank deposits) | New York City, Chicago, Los Angeles (ATM-coded crime: NYC and Chicago only) | 2023–2025 | Tested eight attributes of the ATM site itself (standalone, drive-through, open 24/7, deposits of a bank branch within 50 m, …). Added a second outcome: crimes the police coded as happening *at an ATM*. | Branch deposits: AP gain +0.038 (95% interval +0.009 to +0.069) for ATM-coded crime. Also checked on 2023 data. |
| **09** situational factors, NYC → Chicago | New York City, Chicago, Los Angeles | 2024–2025 | Trained on New York City, tested on Chicago and Los Angeles. Added lighting (311 street-light complaints), bars, liquor stores, late-night places, police stations, highways, branch hours and ATM age. Ran logistic regression, LightGBM and XGBoost. Later additions: environment-only models, population and housing density, public transport, and Chicago-trained vs NYC-trained comparison. | Chicago 2025 (212 ATMs): AP 0.764 (prior crime) vs 0.712 / 0.731 (adding the new factors; logistic / LightGBM). Ranked 2025 risk lists per city in `results/ranked_2025/`. |

Each step's `SUMMARY.md` explains what was done in plain terms. Its own
`README.md` (for step 01, `PROGRESS_SUMMARY.md`; for step 08,
`attribute_search/README.md`) gives the full method, results and reproduction
steps.

### How the steps build on each other

- Steps 02 and 03 each carry their own copy of the inputs they need. Step 04
  reads the panels of steps 02 and 03.
- Steps 05 and 06 read some raw downloads (historical ATM lists, census and EPA
  tables) directly from step 01's `data/raw/`. Step 06 also reuses inputs from
  steps 03 and 05; step 07 starts from step 06's
  verified outputs; steps 08 and 09 start from step 07's core set and model code.
- `data/processed/inherited_sources.csv` and `code_reuse.csv` in steps 05 and 06
  list exactly which files were carried over and from where.

## Notes for reading the files

- **Folder names inside older documents.** The steps were first stored under
  short working names. Reports, protocols and manifests whose fingerprints are
  recorded elsewhere were left byte-for-byte unchanged, so they still refer to
  those names. [docs/folder_name_history.md](docs/folder_name_history.md) gives
  the matching new folder for each one. READMEs and all scripts use the new paths.
- **Large files.** Git does not accept files over 100 MB, so a few large CSVs are
  stored as `.part001`, `.part002`, … with a checksum. Restore them with
  `python tools/large_artifacts.py restore`; check them with
  `python tools/large_artifacts.py verify`. Step 06 has its own copy of this tool
  for its files.
- **Software.** Python 3 with the packages in each step's `requirements*.txt`
  (pandas, numpy, scikit-learn, LightGBM, XGBoost, shapely, pyproj, matplotlib).
  Pinned versions are listed in each step's file.
- **Data sources.** New York State Department of Financial Services ATM list;
  NYPD, Buffalo, Rochester, Chicago and Los Angeles police open-data portals;
  OpenStreetMap via Overpass and HeiGIT ohsome (© OpenStreetMap contributors,
  ODbL); US Census ACS; EPA Smart Location Database; FDIC Summary of Deposits;
  city 311 records. Each step's `source_register.csv` or protocol lists exact
  URLs and download dates.
