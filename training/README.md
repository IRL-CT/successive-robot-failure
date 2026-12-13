# Training

All model code for the three papers. Scripts expect the datasets under [../data/](../data/README.md), which are not distributed.

## Which folder serves which paper

| Folder | What it is | Paper |
|---|---|---|
| [detection/](detection/) | Detection and stage sweeps: window-level classifiers and sequence models, second-level evaluation, embeddings as inputs (sweep version **v4**) | [HRI 2027](../HRI27/README.md) |
| [recovery/](recovery/) | The same model families on the recovery tasks, binary and three-class (**v5**) | [HRI 2027](../HRI27/README.md) |
| [hierarchical_escalation/](hierarchical_escalation/) | Relative-feature models (change relative to the user's own earlier behavior), the recurrent two-level model, and their controls (**v6**) | [HRI 2027](../HRI27/README.md) |
| [analysis/](analysis/) | W&B export, result tables, confusion matrices, recovery delay, per-participant tests, figures | [HRI 2027](../HRI27/README.md) |
| [badnet/](badnet/README_BADNET.md) | Frame-based CNN on raw video (BADNet) | HRI 2027 (supplementary) |
| [minirocket_classifiers/](minirocket_classifiers/) | MiniRocket and `tsai` time-series models, cross-user (`all_models.py`) and within-user (`all_models_intra.py`) | HRI 2027 (supplementary), [NERC 2025](../NERC25/README.md) |
| [rnn/](rnn/) | GRU and LSTM: cross-user sweeps (`*_wandb.py`), single-modality variants, and within-user models (`*_intraparticipant.py`) | [NERC 2025](../NERC25/README.md); earlier cross-user sweeps |
| [linear_classifiers/](linear_classifiers/) | k-NN, MLP, random forest, SGD, SVM: cross-user and within-user (`*_intraparticipant_model.py`), plus per-modality ensembles | [NERC 2025](../NERC25/README.md); earlier cross-user sweeps |
| [transformer/](transformer/) | Transformer encoder, binary and multiclass | earlier cross-user sweeps |
| [binary_models/](binary_models/), [multiclass_models/](multiclass_models/) | First-generation models and baselines | exploratory |
| [feature_extraction/](feature_extraction/README.md) | Audio Spectrogram Transformer, ViT and text-embedding feature extractors | exploratory |
| [common/](common/) | Shared data splits ([create_data_splits.py](common/create_data_splits.py)) and metrics ([get_all_metrics.py](common/get_all_metrics.py)) | all |

`detection/` and `recovery/` are deliberately parallel: the same file names hold the same model, on a different label scheme. `rnn/`, `linear_classifiers/` and `transformer/` are the earlier generation of the cross-user scripts and are kept because the NERC 2025 within-user models live there.

Top-level helpers: [dataset_summary.py](dataset_summary.py) (dataset statistics), [rank_models.py](rank_models.py) (rank sweep runs), [calculate_average_metrics.py](calculate_average_metrics.py), [feature_analysis.py](feature_analysis.py).

## Two training regimes

- **Cross-user (interparticipant)**: train on some participants, test on unseen participants, with 5-fold participant-level cross-validation. This is what the HRI 2027 paper reports.
- **Within-user (intraparticipant)**: train and test on different parts of the same participant's session. This is what the NERC 2025 paper reports.

## Models

**Window-level classifiers** treat each window independently and support binary and multiclass tasks with W&B sweeps. Training folds are rebalanced with SMOTE.

| Model | HRI 2027 detection / stage | HRI 2027 recovery |
|---|---|---|
| Random forest | [detection/rf_model.py](detection/rf_model.py) | [recovery/rf_model.py](recovery/rf_model.py) |
| SGD linear | [detection/sgd_model.py](detection/sgd_model.py) | [recovery/sgd_model.py](recovery/sgd_model.py) |
| SVM | [detection/svm_model.py](detection/svm_model.py) | [recovery/svm_model.py](recovery/svm_model.py) |
| MLP | [detection/mlp_model.py](detection/mlp_model.py) | [recovery/mlp_model.py](recovery/mlp_model.py) |
| k-NN | [detection/knn_model.py](detection/knn_model.py) | [recovery/knn_model.py](recovery/knn_model.py) |

**Sequence models** (GRU, LSTM, Transformer) consume a short sequence of preceding windows and support three fusion strategies, optional bidirectional layers and L1/L2 regularization: `gru_*`, `lstm_*` and `transformer_*` in the same two folders.

- **Early fusion**: modality features are concatenated before the model
- **Intermediate fusion**: each modality is processed by its own recurrent layers, then representations are concatenated and passed through shared layers
- **Late fusion**: each modality is trained by a separate network and the outputs are concatenated for the final classification

**Relative-feature models**: [hierarchical_escalation/escalation_linear.py](hierarchical_escalation/escalation_linear.py) (relative features with a shallow classifier) and [hierarchical_escalation/hier_model.py](hierarchical_escalation/hier_model.py) (window encoder plus session encoder).

Each sweep script launches its own W&B sweep, for example:

```bash
cd training/detection
python3 rf_model.py --project <wandb-project> --count 200 --task binary
```

## Feature sets

| Feature set | Description | Source | # Features |
|---|---|---|---|
| `full` | All facial (AU + gaze), pose (upper-body keypoint deltas) and audio (eGeMAPSv02) features | [interpolate_features.py](../preprocessing/interpolation/interpolate_features.py), [interpolate_pose.py](../preprocessing/interpolation/interpolate_pose.py) | 92 |
| `curated_v5` | Curated features: audio, gaze (average, magnitude, shift), head movement energy, voice activity, verbal response time, cosine distance, zones, audio deltas, repetition metrics | [create_curated_features_dataset.py](../preprocessing/curated_features/create_curated_features_dataset.py), [interpolate_curated_v3.py](../preprocessing/interpolation/interpolate_curated_v3.py), [compute_zones.py](../preprocessing/interpolation/compute_zones.py), [compute_audio_features.py](../preprocessing/interpolation/compute_audio_features.py) | 31 |
| `rf` | Features selected by random-forest importance | [rf_features.py](../preprocessing/rf_features.py) | subset of `full` |
| `selectkbest` | Features selected with scikit-learn's SelectKBest, separately for binary and multiclass labels | [select_k_best.py](../preprocessing/select_k_best.py) | subset of `full` |
| `catch22` | 22 canonical time-series features per column per window (`pycatch22`) | computed during training by `apply_catch22_windowing()` | n_features × 22 |
| `tsfresh` | Automated time-series features (`EfficientFCParameters`) on sliding windows | computed during training by `apply_tsfresh_windowing()` | ~700+ |

In the HRI 2027 scripts, [detection/feature_sets.py](detection/feature_sets.py) aligns the selected sets to the 100 fps grid so they can be combined with text, cosine and embedding inputs.

## Modalities

- **Pose**: upper-body keypoints (nose, neck, shoulders, elbows, wrists, eyes, ears) and their deltas
- **Facial**: OpenFace action units and gaze vectors
- **Audio**: openSMILE eGeMAPSv02 low-level descriptors
- **Text**: CLIP text embeddings of the participant's utterance (PCA-reduced)
- **Cosine**: cosine distance between consecutive utterance embeddings
- **Gemini**: Gemini Embedding 2 audio-visual embeddings (HRI 2027), see [../preprocessing/embeddings/](../preprocessing/embeddings/README.md)

## Windowing and aggregation

Models aggregate the 100 fps frame-level data in sliding windows before training:

- **Window sizes**: 1, 5, 10, 15, 30 frames
- **Strides**: 1, 3, 5, 10 frames
- **Aggregation**: `average` (window mean), `mode`, `last` (last frame)

**Dataset representations**: raw (`reg`), standardized (`norm`), and standardized with PCA retaining 90% of variance (`pca`).

## Evaluation metrics

- **Frame-level** (earlier scripts, [common/get_all_metrics.py](common/get_all_metrics.py)): accuracy, macro precision, recall and F1, AUC, false-negative rate, and earliest detection time.
- **Second-level** (HRI 2027, [detection/eval_utils.py](detection/eval_utils.py)): frames at 100 fps are highly autocorrelated, so the paper scores one prediction per second of interaction (majority vote for labels, mean for probabilities) and reports macro-F1, macro one-vs-rest AUC and false-negative rate, with participant-bootstrap confidence intervals.
