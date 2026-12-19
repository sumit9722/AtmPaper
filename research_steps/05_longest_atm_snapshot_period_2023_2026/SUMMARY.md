# Step 05 summary: longest ATM snapshot period, Feb 2023 – Jan 2026 (New York City, Buffalo, Rochester)

**In one sentence:** this step rebuilt the data panel over the longest
continuous run of ATM-list snapshots that could be recovered (36 monthly
snapshots) with fresh crime downloads; no models were fitted.

[Back to the overall summary](../../SUMMARY.md)

## Question

How far back can the ATM population be reliably reconstructed, and what panel
does that give for modelling?

## What was done

1. A ten-year plan was considered first; its downloads and protocol are kept,
   but it was replaced by this narrower scope because earlier years could not be
   supported by continuous ATM snapshots.
2. Recovered 36 monthly snapshots of the New York State ATM list, from
   22 February 2023 to 15 January 2026.
3. Downloaded fresh crime extracts for 2022–2025, including New York City late
   reports from the current-year feed. 2022 is used only as background crime.
4. Built a full-year panel for 2024–2025 and a separately labelled partial panel
   for 2023 (22 February – 31 December, 313 days). ATMs seen later were never
   assumed to exist in earlier years without snapshot support.
5. Built an alternative "exact identity" panel (same coordinates throughout) as
   a sensitivity check, plus quality, precision and reporting-delay audits and
   an offline map.

## Data

- **2,442 full-year site-years** for 2024–2025.
- **1,271 partial-2023 site-periods.**
- Continuity and exact-identity panels are alternative definitions and should
  not be combined.

## Results

Data only. Remaining concerns recorded: monthly listing does not prove the
ATM was operating, Buffalo coordinates are coarse, earlier report times are
missing for some records, and facility identity and crime-link review were
still to be done.

## What came next

Step 06 moved to three large cities (New York City, Chicago, Los Angeles),
which needed a different ATM source because the state list covers New York only.

## Read more

- [README.md](README.md): overview and file links
- [Data build report](reports/phase_1_2_report.md): full account of how the panel was built
- [Quality and sensitivity checks](reports/quality_and_sensitivity.md)
- [Lessons from earlier steps](reports/lessons_from_previous_attempts.md)
