# Supplement 54: real stops (paper Section 5.4, Appendix A3)

Copies of stored result files; nothing is recomputed. Metric `hit2_5` = hit@2.5 m (protocol [C2.5]); `a` = arm level (%), `b` = matched single frame, `gain` = a − b (pp), `lo`/`hi` = 95 % cluster-bootstrap interval, `did` = dwell gain minus gain at cruise; `phase` in {approach, dwell, departure, slow, accel/brake, cruise}; `group` = query (cross = mean of the changed-condition queries); `rep` = concat (ordered) or pooled.

| File | Content | Source | Supports |
| --- | --- | --- | --- |
| `boreas_profile.csv`, `ithaca_profile.csv` | levels, gains, stop-minus-cruise (`did`) per phase, query, arm, descriptor; also hit@5 and gross-error (`gross25`) metrics; pooled rows | `experiments/reports/data/H2STOP/profile.csv`, `.../ITHACA/H2STOP/profile.csv` | Fig. `fig:phases`; levels, gains, exceptions (JIST S10 L5 night; MegaLoc Ithaca365 queries), gross errors, pooled windows |
| `*_speed_matched.csv` | dwell gain against cruise anchors at nominal speed (post hoc baseline) | `.../H2STOP/speed_matched.csv` | why stop-minus-cruise is not the finding |
| `*_sensitivity.csv` | time windows (T 0.1/1 s, L 3/5) against the step of the map window, per query | `.../H2STOP/sensitivity.csv` | map-window dependence of T 0.1 s; unresolved T 0.1 s harm on Boreas |
| `*_h3_copy.csv`, `*_h3_changed.csv` | real stop frames vs copies of the newest frame; share of windows changed | `.../H2STOP/h3_copy.csv`, `h3_changed.csv` | Table `tab:realcopy` |
| `strips/*.png` | frame strips of every query (rows: T 1 s, stop frames copied, S10 L5, map window) | `experiments/reports/figures/H2STOP_strip_*.png`, `ITHACA_H2STOP_strip_*.png` | Fig. `fig:strips` (control queries) and the strip of every other query |

Not copied: MSLS near-duplicate result, `experiments/reports/MSLS_NEAR.md`.
