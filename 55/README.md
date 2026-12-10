# Supplement 55: remedies and odometry (paper Section 5.5, Appendix A4)

Copies of stored result files; nothing is recomputed. `boreas_*` and `ithaca_*` are the two cities. Gains in pp over the matched single frame at hit@2.5 m (protocol [C2.5]) unless stated; `lo`/`hi` = 95 % cluster-bootstrap interval.

| File | Content | Source | Supports |
| --- | --- | --- | --- |
| `*_gain_over_l1.csv` | gain of every window and remedy over the single frame per phase, query group, descriptor, with intervals (the full methods table) | `experiments/reports/data/H4FIX/gain_over_l1.csv`, `.../ITHACA/H4FIX/gain_over_l1.csv` | Table `tab:remedies` (upper block), counting once, freezing, margin, window length |
| `*_verdict_time.csv`, `*_verdict_s.csv`, `*_verdict_f2c.csv`, `*_f2c_fixed.csv` | paired contrasts for freezing, margin selection/weights, adaptive vs fixed length | `.../H4FIX/verdict_*.csv`, `f2c_fixed.csv` | freezing, quality, window-length paragraphs |
| `*_profile.csv` | all arms incl. pooled windows by phase | `.../H4FIX/profile.csv` | pooled windows behave alike |
| `*_odometry.csv`, `*_odometry_levels.csv` | change (with intervals) and level under simulated odometry error | `.../H4FIX/odometry.csv`, `odometry_levels.csv` | Fig. `fig:odometry`; adaptive window loses its advantage |
| `*_qual_auc.csv`, `*_qual_decision.csv`, `*_qual_offset_check.csv` | AUC of per-frame measures (margin, blur, texture, novelty) for misses and gross errors; lateral-offset check | `.../QUAL/*.csv`, `.../ITHACA/QUAL/*.csv` | quality paragraph |
| `day_odo_summary.csv` | day-pair series [D5], JIST: loss against exact odometry under scale error and drift | `experiments/reports/data/ODO/summary.csv` | earlier odometry runs agree in direction |

Not copied (referenced by path): `experiments/reports/DEDUP.md`, `H1D.md`, `H1G.md`, `E5.md`, `G7.md`, `H4A.md`, `DEGRADE.md`, `M1.md`, `MAPS.md` and `experiments/reports/data/MAPHEAD/m1_loqo.csv` (rows of the lower block of `tab:remedies` and of Table `tab:A5-remedies`).
