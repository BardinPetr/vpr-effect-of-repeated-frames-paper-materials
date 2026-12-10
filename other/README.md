# other: Discussion and Appendix A5 (favourable but unresolved effects)

All files are copies of, or row subsets of, files under `experiments/reports/data/` (read-only). Row subsets keep the original columns.

| File | Content | Source | Supports |
| --- | --- | --- | --- |
| `A5-details.md` | secondary figures of every row of Tables A5 | hand-written from the reports named in it | Appendix A5 |
| `coverage_cross_minus_control.csv` | cross minus control of the coverage term, both cities, two descriptors, three k, ordered and pooled (transcribed from the report table) | `reports/ITHACA.md` (Primary contrast) | Table A5-results, row on changed conditions |
| `boreas_h1dec_coverage_ordered.csv`, `ithaca_h1dec_coverage_ordered.csv` | coverage-term estimates per query, ordered matching, hit@2.5 m (rows term = coverage, kind = x, rep = concat) | `data/H1DEC/terms.csv`, `data/ITHACA/H1DEC/terms.csv` | same |
| `tab_gains.csv` | rung gains of the ladder, D5 | `data/TAB/gains.csv` | rows on windows over the refined single frame |
| `maps_contrasts.csv` | map-drive contrasts | `data/MAPS/contrasts.csv` | second map drive |
| `maphead_m1_loqo.csv` | held-out per-place configuration | `data/MAPHEAD/m1_loqo.csv` | per-place window configuration |
| `boreas_h2stop_profile_T01_dwell.csv`, `ithaca_h2stop_profile_T01_dwell.csv` | T 0.1 s at dwell (rows arm = T0.1*, phase = dwell, hit@2.5 m) | `data/H2STOP/profile.csv`, `data/ITHACA/H2STOP/profile.csv` | T 0.1 s row |
| `*_h4fix_verdict_time.csv`, `*_h4fix_verdict_s.csv`, `*_h4fix_verdict_t_f2b.csv` | remedy verdicts per city | `data/H4FIX/`, `data/ITHACA/H4FIX/` | freeze, counting once, margin-weight rows |
| `calib_metrics.csv`, `calib_night_metrics.csv` | confidence metrics (AUC, gross errors caught) | `data/CALIB/metrics.csv`, `night_metrics.csv` | confidence row; Discussion |
| `sequse_contrasts.csv` | Delta Descriptors contrasts | `data/SEQUSE/contrasts.csv` | Delta Descriptors row |

Not copied (markdown reports only; read them in `experiments/reports/`): `MEGATAB.md`, `E2.md`, `E5.md`, `H4A.md`, `DEGRADE.md`, `MSLS_NEAR.md`.
