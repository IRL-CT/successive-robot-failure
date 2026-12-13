# Training Models to Detect Successive Robot Errors from Human Reactions

Shannon Liu, Maria Teresa Parreira, Wendy Ju. Northeast Robotics Colloquium (NERC) 2025.

[Paper (arXiv:2510.09080)](https://arxiv.org/abs/2510.09080)

## Overview

This paper asks whether a model trained on one person's reactions can detect a robot's successive errors in that same person. It uses the recordings from the [HRI 2025 study](../HRI25_LBR/README.md) and trains **within-participant** (intraparticipant) models: training and test data come from different parts of the same participant's session.

Two tasks:

- **Error detection** (binary): is the robot in an error state?
- **Error stage** (multiclass): which successive error is it?

Reported per-user performance is F1 = 0.92 for error detection and 0.80 for stage. The [HRI 2027 paper](../HRI27/README.md) uses these figures as the within-user ceiling for its cross-user models.

## Method

**Data splitting strategies**, implemented in [training/common/create_data_splits.py](../training/common/create_data_splits.py):

- Error detection (binary classification)
- Multiple error detection (multiclass classification)
- First error to successive errors generalization (binary classification)
- Successive error discrimination (multiclass classification)

**Feature representations**: raw features, normalized features, and normalized features with PCA applied (90% of variance retained).

**Modalities**: facial, pose, audio and text embeddings, in 15 combinations.

**Fusion strategies**:

- Early fusion: modality features are concatenated before the model
- Intermediate fusion: each modality is processed separately, then representations are concatenated
- Late fusion: each modality is trained separately and predictions are combined

## Code

| Model | Binary | Multiclass |
|---|---|---|
| LSTM | [lstm_binary_model_intraparticipant.py](../training/rnn/lstm_binary_model_intraparticipant.py) | [lstm_multiclass_model_intraparticipant.py](../training/rnn/lstm_multiclass_model_intraparticipant.py) |
| GRU | [gru_binary_model_intraparticipant.py](../training/rnn/gru_binary_model_intraparticipant.py) | [gru_multiclass_model_intraparticipant.py](../training/rnn/gru_multiclass_model_intraparticipant.py) |

Within-participant versions of the window-level classifiers (k-NN, MLP, random forest, SGD, SVM) are in [training/linear_classifiers/](../training/linear_classifiers/) as `*_intraparticipant_model.py`, and of the time-series models in [training/minirocket_classifiers/all_models_intra.py](../training/minirocket_classifiers/all_models_intra.py).

Feature extraction and labels are described in [preprocessing/README.md](../preprocessing/README.md).

## Citation

```bibtex
@misc{liu2025training,
  title         = {Training Models to Detect Successive Robot Errors from Human Reactions},
  author        = {Liu, Shannon and Parreira, Maria Teresa and Ju, Wendy},
  year          = {2025},
  eprint        = {2510.09080},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2510.09080}
}
```
