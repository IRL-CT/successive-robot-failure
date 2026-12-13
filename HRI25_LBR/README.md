# "I'm Done": Describing Human Reactions to Successive Robot Failure

Shannon Liu, Maria Teresa Parreira, Wendy Ju.
*2025 20th ACM/IEEE International Conference on Human-Robot Interaction (HRI), Late-Breaking Report, pp. 1458-1462.*

[Paper (doi:10.1109/HRI61500.2025.10974098)](https://doi.org/10.1109/HRI61500.2025.10974098) · [Supplementary material](HRI25_LBR_BadRobotsIRL_supp.pdf)

## Overview

This study explores how people respond to successive conversational errors made by a robot, and how those responses change from one error to the next.

In a user study with 26 participants, people interacted with HelperBot, a robot that was wizarded to make successive conversational errors. The robot failure (not understanding the participant) was verbalized as "Sorry, I do not understand" and occurred at least three times per interaction. The interaction ended with the robot saying "OK, I will call the researcher".

To analyze the reactions, we built a codebook that classifies verbal and non-verbal reactions, and ran a statistical analysis of the relationship between facial, audio and body-pose features and HelperBot's successive errors.

The study produced the dataset used by the two later papers in this repository: [NERC 2025](../NERC25/README.md) (per-user models) and [HRI 2027](../HRI27/README.md) (cross-user models, error stage and recovery).

## Codebook

The codebook for annotating the videos of participants interacting with HelperBot is on page 2 of the [supplementary material](HRI25_LBR_BadRobotsIRL_supp.pdf).

- Plotting code: [plot.ipynb](plot.ipynb), with the helper [sort_csv.py](sort_csv.py)
- Plots: [plots/](plots/)

The annotation tables that the notebook reads are participant data and are not included in this repository.

| | |
|---|---|
| ![Annotation frequencies](plots/annotation_frequencies_wc.png) | ![Response times](plots/response_times_boxplot.png) |

## Statistical analysis

The statistical analysis of the video dataset is on page 3 of the [supplementary material](HRI25_LBR_BadRobotsIRL_supp.pdf).

- Analysis code: [preprocessing/stats/full_statsanalysis.ipynb](../preprocessing/stats/full_statsanalysis.ipynb)
- Feature extraction (OpenFace, OpenPose, openSMILE) and labels: [preprocessing/README.md](../preprocessing/README.md)

## Citation

```bibtex
@inproceedings{liu2025imdone,
  title     = {``I'm Done'': Describing Human Reactions to Successive Robot Failure},
  author    = {Liu, Shannon and Parreira, Maria Teresa and Ju, Wendy},
  booktitle = {2025 20th ACM/IEEE International Conference on Human-Robot Interaction (HRI)},
  year      = {2025},
  pages     = {1458--1462},
  doi       = {10.1109/HRI61500.2025.10974098}
}
```
