# Secondary details of the rows of Tables A5 (paper appendix "Favourable but unresolved effects")

Estimates are paired differences in percentage points [95 % cluster-bootstrap interval] unless stated; sources are under `experiments/reports/`.

## Table A5-results

| Effect | Secondary details | Source |
| --- | --- | --- |
| Window over the equally refined single frame, day (D5, stack, 2.5 m map) | cruise JIST +1.2 [+0.9, +1.5], MegaLoc +0.4 [+0.1, +0.6]; stopped JIST +2.4 [-4.3, +11.1], MegaLoc -1.4 [-6.2, +1.8]; about 1,100 / 280 units would give ±1 pp | MEGATAB.md (Sequence addition) |
| Ordered window over refined single frame, JIST ladder (D5, 5 m map) | stopped -0.5 [-6.1, +5.5]; configuration and older-slot weight change the gain by +0.07 [-0.03, +0.24], +0.27 [-0.53, +1.28], -0.27 [-0.70, +0.20] | TAB.md (rungs 6, 7); `tab_gains.csv` |
| Second map drive, Boreas | all-drives map over one drive, JIST S10 L5 +0.9 [-0.5, +3.6], S5 L3 +0.8 [-0.4, +3.2] (map C); other Boreas cells (map B) at least +1.2 | MAPS.md Section 3; `maps_contrasts.csv` |
| Coverage loss under changed conditions | all twelve cross-minus-control estimates (both cities, three k, ordered and pooled) in `coverage_cross_minus_control.csv`; pooled windows have no consistent sign | ITHACA.md (Primary contrast) |
| Ordered concatenation at stopped anchors (D5) | slow +3.5 [-0.7, +8.3]; 138 / 104 / 65 units (moving / slow / stopped) | E2.md (Regimes, strict) |
| T 0.1 s below single frame at dwell | Ithaca365 MegaLoc -27.8 [-41.6, -13.3], 79 units; all dwell values in `*_h2stop_profile_T01_dwell.csv` | H2STOP.md; ITHACA.md (H2) |
| Natural near-duplicates (MSLS) | 282 of 5,752 windows (4.9 %); near-duplicates in 38 of 166 sequences | MSLS_NEAR.md |

## Table A5-remedies

| Effect | Secondary details | Source |
| --- | --- | --- |
| Per-place window configuration | Ithaca365 MegaLoc +0.6 against fixed S10 L5; per-anchor oracle above best fixed configuration by 4.2, 3.8, 5.8, 6.0 pp (Boreas MegaLoc, JIST; Ithaca365 MegaLoc, JIST) | MAPS.md Section 2; `maphead_m1_loqo.csv` |
| Slot shift ±2 m | over random shifts +1.09 [+0.14, +2.32]; about 800 units for ±1 pp (stops: 61 units, about 1,350) | H4A.md |
| Freeze at last frame with speed >= 1.39 m/s | Ithaca365 MegaLoc +21.7 [+9.8, +34.4], JIST +27.4 [+16.0, +38.8]; three of four cells above 0 | H4FIX.md; `*_h4fix_verdict_time.csv` (variant F1p) |
| Counting each view once, T 0.1 s | Ithaca365 +27.8 [+13.9, +41.7], +39.7 [+26.5, +51.0] | H4FIX.md; `*_h4fix_verdict_time.csv` (variant F2) |
| Margin weights, S10 L5 | JIST -1.62 [-3.70, -0.51] (Boreas), -1.42 [-2.06, -0.84] (Ithaca365); JIST Boreas dwell gain over the single frame -0.9 -> +12.5 [+2.0, +21.4], cruise gain +15.2 -> +11.7 | H4FIX.md; METHODS.md; `*_h4fix_verdict_s.csv` |
| Margin weights, T 1 s at dwell | Boreas cruise +4.6 [+3.5, +5.7] (MegaLoc), +2.9 [+2.1, +4.0] (JIST); Ithaca365 dwell +4.5 [+0.9, +9.9], +0.6 [-0.1, +1.7]; window stays 36 to 38 pp below single frame at cruise (Boreas) | H4FIX.md (F2b on time windows); METHODS.md; `*_h4fix_verdict_t_f2b.csv` |
| Margin weights on corrupted frames | five slots: +0.12 [+0.05, +0.22] (MegaLoc), +0.08 [+0.02, +0.15] (JIST); both_trim +0.20 [-0.02, +0.59] | DEGRADE.md |
| Buffer alignment with odometry vs distance window | sign as in E5.md: buffer minus distance window -3.9 [-8.6, +0.9]; about 1,500 stop units for ±1 pp | E5.md |

## Table A5-other

| Effect | Secondary details | Source |
| --- | --- | --- |
| Sequence confidence over the retrieval margin | day: slot agreement S10 L5 +.088 [+.029, +.159] (JIST), +.109 [+.028, +.210] (MegaLoc), cruise only; JIST day margin -.050 [-.104, +.010]; night: 92.6 % [88.4, 96.1] of gross errors rejected when the 90 % most confident anchors are accepted, against 60.1 % [52.6, 70.0] for the single frame; about 20,700 units for ±.01 | CALIB.md; `calib_metrics.csv`, `calib_night_metrics.csv` |
| Delta Descriptors | about 3,800 units for ±1 pp | SEQUSE.md; `sequse_contrasts.csv` |
