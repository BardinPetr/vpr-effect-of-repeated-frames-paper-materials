# Supplement 51: Sections 5.1 (where a sequence helps) and 5.2 (windows must match the map)

Copies of stored results in `experiments/reports/data/` (paths relative to it). Protocol tags as in the paper: [C2.5] = hit@2.5 m, paper-plan protocol; [D5] = hit@5 m, Boreas day pairs.

| File | Content | Source | Supports |
| --- | --- | --- | --- |
| `h0p-boreas-results.csv`, `h0p-ithaca-results.csv` | per query, descriptor, contrast (S10L5-L1, S5L3-L1), refined and unrefined, metrics hit2_5, hit5, gross25, median error; paired differences with 95 % intervals | `H0P/results.csv`, `ITHACA/H0P/results.csv` | Table 1; "gain stays without refinement"; control gains as much as changed conditions |
| `maphead-floor.csv`, `maphead-bands.csv` | geometric floor per query; hit@2.5 overall and among feasible anchors | `MAPHEAD/floor.csv`, `MAPHEAD/bands.csv` | Floor column; "above 97 % among representable anchors" |
| `tab-ladder.csv`, `tab-gains.csv` | JIST ablation ladder on day pairs (hit@5; level and gain over previous rung) | `TAB/ladder.csv`, `TAB/gains.csv` | refined single frame as baseline; time-oracle stack 98 % -> 83 % |
| `megatab-ladder.csv`, `megatab-contrasts.csv` | same ladder for both descriptors on shared anchors; paired contrasts (all, cruise, stopped) | `MEGATAB/ladder.csv`, `MEGATAB/contrasts.csv` | refinement vs slot-wise gain; unresolved window gain (also Table A5-results) |
| `cond-night-rates.csv`, `cond-night-gains.csv` | Boreas night pairs: levels and paired gains | `COND/night_rates.csv`, `COND/night_gains.csv` | gain under appearance change, not due to refinement |
| `cond-robotcar-summary.csv`, `cond-msls-summary.csv` | RobotCar night and MSLS: window minus single frame by criterion | `COND/robotcar_summary.csv`, `COND/msls_summary.csv` | RobotCar gain vanishes at 25 m; MSLS gain depends on criterion |
| `maps-contrasts-boreas.csv`, `maps-contrasts-ithaca.csv` | second map drive: levels, differences to the one-drive map, gain over L1 (feasible anchors) | `MAPS/contrasts.csv`, `ITHACA/MAPS/contrasts.csv` | part of the one-drive gain is map coverage |
| `e6-summary.csv` | hit rate against query/map step ratio, all arms, map steps, lengths | `E6/summary.csv` | Figure `fig:stepratio`; tolerance by window design |
| `e2-summary.csv` | concatenation and pooled windows against the single frame, step and length generalisation, regimes | `E2/summary.csv` | slot-wise flat in slots/step, pooled falls with span |
| `g3c-collapse-R2.csv` | cross-validated R2 of step, duration, speed | `G3c/collapse_R2.csv` | "step in metres decides" |
| `g4b-peak-height.csv`, `g4b-curve-by-ratio.csv`, `g5b-width.csv`, `g5b-amplitude.csv` | peak height and width against map window length and step | `G4b/`, `G5b/` | peak at the map step; narrows with window length |
| `g7b-lag-by-arm.csv`, `g6c-lag-by-arm-speed.csv` | direction of the error (past / future shares); shift by speed bin | `G7/G7b_lag_by_arm.csv`, `G6c/lag_by_arm_speed.csv` | directional error; shift constant in metres |
| `h2stop-speed-matched-boreas.csv`, `h2stop-speed-matched-ithaca.csv` | time windows while moving, all cruise and near nominal speed | `H2STOP/speed_matched.csv`, `ITHACA/H2STOP/speed_matched.csv` | Table `tab:timewin` |
| `mech-1b-grid.csv`, `m2-gain-vs-K1.csv` | map built by distance or time; five steps per keyframe | `MECH/MECH_1b_grid.csv`, `M2/gain_vs_K1.csv` | building the map the same way does not remove the mismatch |

Not copied (no CSV, numbers in the report tables): corrupted newest frame (`reports/DEGRADE.md`; data `data/DEGRADE/table.csv`, 2.7 MB), pooled-window symmetry (`reports/P1b.md`).
Table 1, `tab:timewin` and Figure `fig:stepratio` are built from these CSVs by `notebooks/PAPER_fig_51.py`.
