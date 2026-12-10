# The Effect of Repeated Frames on Sequence-Based Place Recognition — materials

Detail files behind the figures and summary tables of the paper *The Effect of Repeated Frames on Sequence-Based Place Recognition* (P. Bardin, manuscript in preparation). The paper cites them by path, e.g. `51/h0p-boreas-results.csv`.

Every folder has a README that lists each file, its content, the stored result it was copied from, and the claim of the paper it supports.

| Folder | Paper part |
| --- | --- |
| [`51/`](51/) | §5.1 Where a sequence helps; §5.2 Windows must match the map |
| [`53/`](53/) | §5.3 What a repeat does |
| [`54/`](54/) | §5.4 Real stops (incl. frame strips of every query) |
| [`55/`](55/) | §5.5 Remedies and odometry |
| [`other/`](other/) | §6 Discussion, Appendix A (favourable but unresolved effects) |

Conventions: hit rates in %, differences in percentage points; intervals are 95 % cluster-bootstrap intervals; protocol tags as in the paper ([C2.5]: hit@2.5 m on Boreas and Ithaca365; [D5]: hit@5 m on Boreas day pairs). Source paths in the folder READMEs (`experiments/reports/...`) refer to the code repository, which will be linked here when it is released.

Frame images in `54/strips/` are derived from the Boreas and Ithaca365 datasets and remain subject to their terms of use.
