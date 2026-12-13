# When at First You Don't Succeed: Detecting Error, Stage, and Recovery in Successive Robot Failure

Maria Teresa Parreira, Shannon Liu, Wendy Ju. Cornell University.
*Proceedings of the 2027 ACM/IEEE International Conference on Human-Robot Interaction (HRI '27), March 8-12, 2027, Santa Clara, CA, USA.*

[Project page](https://irl.tech.cornell.edu/successive-robot-failure/) · [Paper (ACM DL)](https://doi.org/10.1145/3833868.3874422) · [Supplementary material](../docs/static/pdfs/supplementary.pdf) · [Video](https://irl.tech.cornell.edu/successive-robot-failure/#video)

The camera-ready PDF is distributed by ACM and is not stored in this repository; use the DOI link.

![Setup and interaction vignette: a participant tells the robot they have finished a survey; the robot fails to understand three times (Error I, II, III) before acknowledging them (Recovery).](../docs/static/images/teaser.jpg)

*Setup and interaction vignette from Liu et al. (2025), adapted with permission. The robot fails to understand the participant three times in succession before acknowledging them.*

## Contents

1. [Summary](#summary)
2. [Dataset and tasks](#dataset-and-tasks)
3. [Inputs](#inputs)
4. [Models and evaluation](#models-and-evaluation)
5. [Results](#results)
6. [From paper tables to code](#from-paper-tables-to-code)
7. [Running it](#running-it)
8. [Citation](#citation)

## Summary

When robots make mistakes in interaction, users react, and those reactions are a signal the robot can monitor. Using a dataset (N = 24) in which a social robot fails to understand its user three times before acknowledging them, we train models on three tasks: detecting ongoing error, identifying which of the three errors is underway, and detecting the recovery phase. All results are **cross-user**: every model is tested on participants it has never seen.

- Error detection generalizes to unseen participants (macro-F1 0.79), and performance is comparable across feature representations.
- Error-stage identification is poor from absolute behavioral state, and improves when features express change relative to the user's own earlier behavior.
- A large share of recovery reactions are read as ongoing error: the behavioral signature of failure persists past the robot's repair.

## Dataset and tasks

We use the dataset of Liu et al. (2025), collected under an exempt IRB protocol; no new data were collected. Participants completed a survey on a tablet and were told to notify HelperBot (a NodBot, operated by Wizard-of-Oz) aloud when finished. The robot answered "Sorry, I do not understand" to the first three attempts (Error I, II, III) and acknowledged the fourth ("Okay, I will call the researcher"). Thirty participants completed the study and 24 form the dataset; sessions lasted 40.1 ± 5.3 s.

Every session has five contiguous phases: **survey → Error I → Error II → Error III → recovery**. At 100 fps the dataset holds 96,253 frames, of which 22,420 (23%) are recovery.

| Task | Classes | Frames | Class balance |
|---|---|---|---|
| Detection | survey vs. error | 73,833 | 34% / 66% |
| Stage | survey / Error I / II / III | 73,833 | 34 / 18 / 22 / 25% |
| Recovery (binary) | error vs. recovery | 70,894 | 68% / 32% |
| Recovery (3-class) | survey / error / recovery | 96,253 | 26 / 50 / 23% |

The recovery phase is its own class, not a second instance of "no error". Labels are built in [training/detection/label_utils.py](../training/detection/label_utils.py) (drops the recovery block for detection and stage) and [training/recovery/recovery_labels.py](../training/recovery/recovery_labels.py) (relabels around it).

The data are not public. See [data/README.md](../data/README.md).

## Inputs

All inputs describe the participant. The robot's utterances are located with speaker diarization (pyannote) and silenced before any acoustic feature or embedding is computed.

| | Modality | Dim. | Source |
|---|---|---|---|
| F | Facial action units + gaze | 43 | OpenFace 2.0 |
| A | Acoustic, participant turns | 25 | openSMILE eGeMAPS |
| P | Upper-body pose | 24 | OpenPose |
| T | Utterance content | 512 | CLIP text encoder |
| C | Utterance change | 1 | cosine distance between consecutive T |
| G | Audio-visual embedding | 128-3072 | Gemini Embedding 2 |

- **Engineered features** are aligned by linear interpolation to a common 100 fps grid, then aggregated into sliding windows (1-30 frames, stride 1-10) by mean, mode or last frame. Code: [preprocessing/](../preprocessing/README.md).
- **Feature-selected subsets**: random-forest importance (22 features), univariate F-test (10) and a behaviorally curated set (31). Composed with the modalities in [training/detection/feature_sets.py](../training/detection/feature_sets.py).
- **Pretrained embeddings**: each consecutive one-second clip (480p, 30 fps) is embedded with Gemini Embedding 2, video only and video with the participant's speech, at 128, 256, 768 and 3072 dimensions; L2-normalized and z-scored per dimension. Code: [preprocessing/embeddings/](../preprocessing/embeddings/README.md), [normalize_embeddings.py](../training/detection/normalize_embeddings.py), [validate_embeddings.py](../training/detection/validate_embeddings.py).
- **Relative features**: from the 1 Hz feature stream and a window of w ∈ {1, 2, 3, 5} s, we compute *current* (window mean), *Δbase* (current minus the participant's first b seconds), *Δprev* (current minus the previous window) and *drift* (current minus the running mean of all previous windows). Each block can be switched off. Code: [training/hierarchical_escalation/escalation_linear.py](../training/hierarchical_escalation/escalation_linear.py).

## Models and evaluation

- **Window-level classifiers**: random forest, SGD linear models, SVM, MLP, k-NN.
- **Sequence models**: GRU, LSTM, Transformer over up to 3 s of preceding windows, with early, intermediate or late fusion.
- **Relative-feature models**: logistic regression, SGD, random forest or MLP on the relative features.
- Also evaluated, none better: BADNet (frame-based CNN), MiniRocket, four `tsai` architectures and per-modality ensembles. See [training/README.md](../training/README.md).

Evaluation is 5-fold participant-level cross-validation (60/20/20 train/validation/test by participant, fixed seed), with hyperparameters chosen on validation folds by random search in Weights & Biases. Window-level training folds are rebalanced with SMOTE after windowing; validation and test folds are never resampled.

Metrics are computed **over seconds of interaction**, not frames: model outputs within a second are reduced by majority vote (labels) or mean (probabilities). We report macro-F1 (primary), macro one-vs-rest AUC and the false-negative rate, with 95% confidence intervals from 1,000 bootstrap resamples of participants. Code: [training/detection/eval_utils.py](../training/detection/eval_utils.py).

## Results

Best cross-user configuration per task (paper Table 7).

| Task | Configuration | F1 | SD | 95% CI | AUC | FNR |
|---|---|---|---|---|---|---|
| Detection | RF, 700 trees, depth 5; F+P+T + Gemini 3072-D (video+audio) | 0.789 | 0.051 | [0.70, 0.87] | 0.853 | 0.066 |
| Stage | SGD (α = 0.01); F+T, RF-importance set (22) | 0.469 | 0.050 | [0.36, 0.55] | 0.695 | 0.523 |
| Stage (relative) | RF; P + G256 (video+audio), curated set; w = 5 s, stride 2 s; Δbase + Δprev + drift | 0.631 | 0.033 | [0.56, 0.70] | 0.845 | 0.371 |
| Detection (relative) | Logistic regression; A, full set; w = 5 s, stride 2 s; Δbase + Δprev + drift | 0.959 | 0.015 | [0.93, 0.99] | 0.981 | 0.031 |
| Recovery (binary) | RF, 200 trees, depth 10; F+A+P + Gemini 128-D (video+audio) | 0.735 | 0.034 | [0.62, 0.82] | 0.847 | 0.474 |
| Recovery (3-class) | RF, 200 trees, depth 5; F+A+P + Gemini 768-D (video+audio) | 0.682 | 0.026 | [0.59, 0.77] | 0.836 | 0.328 |

The relative-detection number needs care: the whole gain comes from the own-baseline term (Δbase), and it falls to 0.717 and 0.575 when the session start is uncertain by 5 s and 10 s. We read it as per-user calibration from a window known to precede the first failure, not as evidence that relative features help detection.

Absolute versus relative features on the same pipeline (paper Table 6; 5 s windows, 2 s stride, mean over three seeds):

| Features | Detection | Stage |
|---|---|---|
| Absolute, best of Table 2 | 0.789 | 0.469 |
| Absolute (current only), 5 s windows | 0.676 | 0.458 |
| Δprev + drift | 0.673 | 0.620 |
| Δprev + drift + Δbase | 0.959 | 0.618 |

Confusion matrix of the best three-class recovery model (paper Table 4; rows true, columns predicted, row-normalized, 964 seconds from 24 participants):

| | survey | error | recovery |
|---|---|---|---|
| **survey** | 0.628 | 0.368 | 0.004 |
| **error** | 0.106 | 0.764 | 0.130 |
| **recovery** | 0.067 | 0.318 | 0.615 |

Recovery delay (paper Table 5): for the best binary recovery model, 22 of 24 participants reach a sustained recovery prediction, at a median of 5.0 s (IQR 3-6) into a phase that lasts about 10 s; 47% of recovery-phase seconds are classified as error.

Full per-input-set tables are in the paper (Tables 2 and 3), the supplementary material, and as CSV in [analysis_results/](../analysis_results/README.md).

## From paper tables to code

| Paper | Produced by | Result files in this repo |
|---|---|---|
| Table 2: detection and stage, per input set | sweeps in [training/detection/](../training/detection/); tables by [make_ablation_tables.py](../training/analysis/make_ablation_tables.py) | [ablation_v4_detection_binary.csv](../analysis_results/ablation_v4_detection_binary.csv), [ablation_v4_detection_multiclass.csv](../analysis_results/ablation_v4_detection_multiclass.csv) |
| Table 3: recovery, per input set | sweeps in [training/recovery/](../training/recovery/); tables by [make_ablation_tables.py](../training/analysis/make_ablation_tables.py) | [ablation_v5_recovery_binary.csv](../analysis_results/ablation_v5_recovery_binary.csv), [ablation_v5_recovery_multiclass.csv](../analysis_results/ablation_v5_recovery_multiclass.csv) |
| Table 4: three-class confusion matrix | [confusion_3class.py](../training/analysis/confusion_3class.py), [confusion_second_level.py](../training/analysis/confusion_second_level.py) | [confusion_3class_best.csv](../training/analysis/confusion_3class_best.csv) |
| Table 5: recovery delay | [run_headline.py](../training/analysis/run_headline.py) (retrains with stored probabilities), [recovery_decay.py](../training/analysis/recovery_decay.py) | aggregate trajectories: `training/analysis/decay_recov_*_trajectory.csv`, `training/analysis/rebuttal/decay_best_exact_k{2,3,4}_trajectory.csv` |
| Table 6: absolute vs. relative, and the four controls | [escalation_linear.py](../training/hierarchical_escalation/escalation_linear.py), [rebuttal_controls.py](../training/hierarchical_escalation/rebuttal_controls.py), [run_noise_control.py](../training/hierarchical_escalation/run_noise_control.py) | [relative_controls.csv](../training/analysis/rebuttal/relative_controls.csv), [noise_control_escalation.csv](../training/hierarchical_escalation/noise_control_escalation.csv), [v6_validated_summary.csv](../analysis_results/v6_validated_summary.csv) |
| Table 7: best configuration per task | [run_headline.py](../training/analysis/run_headline.py) (`HEADLINE` list) | tables above |
| Per-participant scores and paired tests | [per_participant_and_paired.py](../training/analysis/per_participant_and_paired.py) | regenerated locally (per-participant tables are not published) |
| Elapsed-time checks | [elapsed_time_baseline.py](../training/analysis/elapsed_time_baseline.py), [time_matched_eval.py](../training/analysis/time_matched_eval.py) | `training/analysis/time_matched_*.csv` |

In the code and in the W&B project names, the sweeps are versioned: **v4** is detection and stage, **v5** is recovery, **v6** is the relative-feature ("hierarchical escalation") arm.

## Running it

The scripts expect the datasets under [data/](../data/README.md), which are not distributed. With data in place:

```bash
# 1. Uncapped export of all sweep runs from W&B, then the per-input-set tables
python3 training/analysis/export_all_wandb.py --entity <your-wandb-entity> \
    --projects brirl_gemini_v4_linear brirl_gemini_v4_deep \
               brirl_gemini_v5_recovery_linear brirl_gemini_v5_recovery_deep \
               brirl_hier_escalation_v6 --out analysis_results/raw --skip-existing
python3 training/analysis/make_ablation_tables.py --raw analysis_results/raw --out analysis_results
python3 training/analysis/make_v6_summary.py     --raw analysis_results/raw --out analysis_results

# 2. Relative-feature controls (CPU only, about 15 minutes)
cd training/hierarchical_escalation && python3 rebuttal_controls.py --n_jobs 8 --n_boot 500
```

Each sweep script (`rf_model.py`, `gru_binary_model_wandb.py`, ...) in `training/detection/` and `training/recovery/` is a W&B agent: it registers its own sweep grid and runs trials. `submit_all.sh` in those folders shows how the jobs were launched on a SLURM cluster. The control analyses are described in [training/analysis/rebuttal/README.md](../training/analysis/rebuttal/README.md).

## Citation

```bibtex
@inproceedings{parreira2027successive,
  title     = {When at First You Don't Succeed: Detecting Error, Stage, and Recovery in Successive Robot Failure},
  author    = {Parreira, Maria Teresa and Liu, Shannon and Ju, Wendy},
  booktitle = {Proceedings of the 2027 ACM/IEEE International Conference on Human-Robot Interaction},
  series    = {HRI '27},
  year      = {2027},
  month     = mar,
  location  = {Santa Clara, CA, USA},
  publisher = {ACM},
  address   = {New York, NY, USA},
  isbn      = {979-8-4007-2893-8},
  numpages  = {9},
  doi       = {10.1145/3833868.3874422},
  url       = {https://doi.org/10.1145/3833868.3874422},
  keywords  = {robot error, failure recovery, successive error, conversational repair, social signals, cross-user generalization}
}
```

## Acknowledgments

We thank Sukruth Gowdru Lingaraju for help in collecting the original dataset, and Rei Lee for lending a NodBot for the interactions with participants.
