# Supplement 53: Section 5.3 (what a repeat does)

Copies of stored results in `experiments/reports/data/` unless noted. Protocol [C2.5] = hit@2.5 m (moving anchors); [D5] = hit@5 m on Boreas day pairs.

| File | Content | Source | Supports |
| --- | --- | --- | --- |
| `terms-boreas.csv`, `terms-ithaca.csv` | every decomposition term (coverage, weighting, added repetition; exact and real repeats; literal map-window variant) per query, matcher, descriptor, K or k, metric (hit2_5, hit2_5_top1, gross25, p50_error, hit5), with 95 % intervals | `H1DEC/terms.csv`, `ITHACA/H1DEC/terms.csv` | Figure `fig:terms`; displacement vs removal; changed-condition contrast; established terms |
| `levels-boreas.csv`, `levels-ithaca.csv` | levels of R and Rm K per window, matcher, descriptor, query | `H1DEC/levels.csv`, `ITHACA/H1DEC/levels.csv` | pooled five-view window localises worse than a shorter one |
| `radius.csv` | share of anchors within 2.5, 5, 10, 25 m for R, A1, A4, D1, D3, both descriptors (point estimates) | derived by `notebooks/PAPER_fig_53.py` from `artifacts/runs/H1DEC`, `artifacts/runs/ITHACA_H1DEC` | Table `tab:radius` (MegaLoc) and its JIST counterpart |
| `mech-1a-dose.csv` | copies of the newest or middle frame against unchanged or matched map, by k | `MECH/MECH_1a_dose.csv` | Figure `fig:posmech`a; loss disappears with a matched map |
| `pos-2a-positions.csv` | copies of the oldest, middle, newest frame at k = 4, 16 | `POS/POS_2a_positions.csv` | Figure `fig:posmech`b; centroid shift |

Not copied (numbers in reports): Boreas day-pair copies and real preceding frames (`reports/PAIRS.md`); MSLS dose-response and paired intervention (`experiments/harness.md`, `jist-msls.md`). The text states their findings in words.
