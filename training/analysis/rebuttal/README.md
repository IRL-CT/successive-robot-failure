# Control analyses for the HRI 2027 paper

Follow-up analyses run during the review of the [HRI 2027 paper](../../../HRI27/README.md): temporal controls for the relative features, the matched absolute-versus-relative comparison, the recovery-delay rule check, and the effect of SMOTE. Every number is produced by a script in this repository and written to this folder.

| Analysis | Script | Output |
|---|---|---|
| Temporal controls (noise input, label shift, within-phase shuffle, unknown onset), matched block ladder, baseline-length sweep, pooled 4x4 confusion for the relative arm | [rebuttal_controls.py](../../hierarchical_escalation/rebuttal_controls.py) (CPU, about 15 minutes; job file `rebuttal_controls.sub`) | [relative_controls.csv](relative_controls.csv) |
| Relative-arm sweep tables, as swept | [pull_v6_escalation_export.py](../pull_v6_escalation_export.py) | `v6_escalation_export.csv` (regenerated, not in git) |
| Exact reruns of the best recovery and stage models with stored probabilities, and their SMOTE-off twins | [run_headline.py](../run_headline.py) `--only 10..16` (job files `headline_rebuttal_A.sub`, `headline_rebuttal_B.sub`) | `headline_predictions_rebuttal_{A,B}.csv` (regenerated, not in git) |
| Second-level 4x4 confusion matrix for the absolute stage model | [confusion_second_level.py](../confusion_second_level.py) | [confusion_stage_absolute.csv](confusion_stage_absolute.csv) |
| Recovery delay at k = 2, 3, 4 consecutive seconds on the best model | [recovery_decay.py](../recovery_decay.py) | `decay_best_exact_k{2,3,4}_trajectory.csv` (aggregate; per-participant tables are not in git) |
| Everything above, as one markdown report | [rebuttal_report.py](../rebuttal_report.py) | `REBUTTAL_RESULTS.md` (regenerated, not in git) |

Code added for these analyses is additive, and the defaults reproduce the published pipeline:

- a `use_smote` config switch in `detection/{rf,sgd}_model.py` and `recovery/{rf,sgd}_model.py`;
- headline configs 10-16 in `run_headline.py` (exact reproductions of the best recovery and absolute stage runs, and their SMOTE-off twins);
- the scripts listed above. Nothing in `escalation_linear.py`, `hier_data.py` or the published registries was modified.

The job files are SLURM scripts; set `PYBIN` to your environment's Python interpreter.
