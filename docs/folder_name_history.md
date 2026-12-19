# Old folder names → current folders

Many reports, protocols and manifests were left byte-for-byte unchanged when the
repository was reorganised, because their SHA-256 fingerprints are recorded in
other files. They still use the working names below. Read any such path with the
new folder in its place.

| Name used inside older documents | Current location |
| --- | --- |
| *(repository root)*: `data/`, `scripts/`, `results/`, `reports/`, `protocol/`, `summary.md`, `query.json`, `export (1–3).json`, `sorted_data.csv`, `requirements*.txt` | `research_steps/01_first_build_nyc_buffalo_rochester/` (`summary.md` is now `PROGRESS_SUMMARY.md`) |
| `restart_2024_2025/` | `research_steps/02_rebuild_2024_2025_nyc_buffalo_rochester/` |
| `restart_3_0/` (Restart 3) | `research_steps/03_housing_context_features/` |
| `restart_4_0/` (Restart 4) | `research_steps/04_prior_crime_benchmark_and_city_transfer/` |
| `restart5_0/` (Restart 5) | `research_steps/05_longest_atm_snapshot_period_2023_2026/` |
| `restart6_0/` (Restart 6) | `research_steps/06_nyc_chicago_la_openstreetmap_panel/` |
| `restart7_0/` (Restart 7) | `research_steps/07_data_corrections_and_environment_test/` |
| `restart8_0/` (Restart 8) | `research_steps/08_atm_specific_attributes_bank_deposits/` |
| `restart9_0/` (Restart 9) | `research_steps/09_situational_factors_nyc_to_chicago/` |
| `PAPER_REVIEW.md` | `research_steps/07_data_corrections_and_environment_test/PAPER_REVIEW.md` |
| `README.md` (old front page) | `docs/archive/previous_top_level_readme.md` |
| `scripts/large_artifacts.py`, `large_artifacts.json` | `tools/large_artifacts.py`, `tools/large_artifacts.json` |
| `Research Execution Blueprint ….pdf` | `docs/planning/research_execution_blueprint.pdf` |
| `Research Redesign Plan ….pdf` | `docs/planning/research_redesign_plan.pdf` |
| `IEEE_template_original.tex` | `paper/ieee_template_original.tex` |
| `phase_1_2_package.zip` (not in git, >100 MB) | `research_steps/01_first_build_nyc_buffalo_rochester/phase_1_2_package.zip` |

Older files and folder names inside the steps (for example `results/phase4/`)
number the parts of each step. "Phase 1" to "Phase 5" mean: 1 study definition, 2 ATM and crime
data panel, 3 environmental features, 4 prediction models, 5 city-transfer
experiments.
