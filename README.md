# WAAM-Datasets

Single-bead wire arc additive manufacturing (WAAM) records for 316LSi and ER70S-6, with an evidence-tier audit. This repository is the shared dataset for three papers; each paper has its own code repository that cites this one.

## Contents
- `data/316LSi_source.xlsx`, `data/ER70S6_source.xlsx`: audited workbooks, unaltered.
- `data/processed_316LSi_tiered.csv`, `data/processed_ER70S6_tiered.csv`: one row per run with its evidence `tier`.
- `data/schema.json`: field definitions. Width is the half-height width (W2).
- `results/contested_316LSi_rows.csv`: 902 316LSi rows (100 height profiles) that appear under more than one setting.
- `code/tiers.py` (tier assignment), `code/contested_rows.py`, `code/audit_workbook.py` (generic workbook audit).

## Measurement Evidence and Classification

Records are classified according to the traceability and consistency of their recorded height measurements.

Tier A – Component-supported: Height measurements can be reproduced from component records in the source workbooks. For 316LSi, the recorded height is calculated from the lower and upper profile blocks. For ER70S-6, Sheet1 measurements agree with the corresponding a+b components in Sheet2.

Tier B – Uncontested total (ER70S-6 only): Recorded height totals without component-level records or identified conflicts.

Excluded – Unsupported or inconsistent: Records containing overwritten formulas, discrepancies with their component measurements, or insufficient supporting evidence.

For 316LSi, the lower and upper profile blocks represent measurements on opposite sides of the defined zero baseline, distinguishing profile deviations below and above that reference.

The profilometry data were acquired using a Keyence VR-6000 system. The typical lateral sampling interval was 5–10 µm per pixel, with vertical measurement repeatability of approximately ±2–5 µm.

Width is reported as the half-height width (W2), based on the recorded workbook values; corresponding component-level measurements are not available.

## Data Integrity and Known Limitations

The source workbooks contain inconsistencies that are retained and documented rather than silently corrected.

## 316LSi

Of 1,010 height records in sheet L1, 914 contain typed numerical values rather than formulas.

A total of 902 records, representing 100 height profiles, appear under multiple process settings.

Sheets STUDY-2 and STUDY-3 duplicate data in L1.

## ER70S-6

124 input cells fall outside the nominal experimental protocol ranges.

41 recorded Sz values disagree with their corresponding Sheet2 component values.

## Data availability

Raw Keyence profilometry files and power-source logs were unavailable for independent reprocessing.

Width measurements are recorded values without stored component-level evidence.

The following experimental metadata were confirmed by the authors: wire feed speed (WFS) in inches per minute (in/min), wire diameter of 0.9 mm, A36 substrate dimensions of 150 × 100 × 9.5 mm, shielding gas flow rate of 20–25 L/min, and Keyence VR-6000 profilometry.

## Reproduce
```
pip install -r requirements.txt
python code/tiers.py
python code/contested_rows.py
```
Run from the repository root.

## Release Status and Licensing

The dataset has been prepared for public release with DOI 10.5281/zenodo.25532086

The repository is publicly available under the [Apache License 2.0]LICENSE. The licence permits use, modification, and redistribution subject to its applicable terms and conditions.

Original Keyence profilometry files and power-source logs were not available to the authors and are therefore not included in this repository.

## Citation

Ebika, B., Ramasamy, V., Lewandowski, J., & Loparo, K. A. Evidence-Tiered Auditing and Condition-Disjoint Benchmarking of Single-Bead Wire Arc Additive Manufacturing Records: The WAAM Logger Framework. Unpublished manuscript, Case Western Reserve University, Cleveland, OH, USA. Zenodo. https://doi.org/10.5281/zenodo.25532086
