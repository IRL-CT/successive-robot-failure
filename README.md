# When at First You Don't Succeed: Detecting Error, Stage, and Recovery in Successive Robot Failure

**[Maria Teresa Parreira](https://www.mariateresaparreira.com/), [Shannon Liu](https://github.com/shannon-jliu), [Wendy Ju](https://wendyju.com/)**
Cornell University

*ACM/IEEE International Conference on Human-Robot Interaction (HRI '27), Santa Clara, CA, USA, March 2027*

[**Project page**](https://irl.tech.cornell.edu/successive-robot-failure/) · [**Paper**](https://doi.org/10.1145/3833868.3874422) · [**Supplementary material**](docs/static/pdfs/supplementary.pdf) · [**Video**](https://irl.tech.cornell.edu/successive-robot-failure/#video) · [**Code**](https://github.com/IRL-CT/successive-robot-failure)

![Setup and interaction vignette: a participant tells the robot they have finished a survey; the robot fails to understand three times (Error I, II, III) before acknowledging them (Recovery).](docs/static/images/teaser.jpg)

*Setup and interaction vignette from Liu et al. (2025), adapted with permission. A social robot fails to understand the participant three times in succession (Error I, II, III) before acknowledging them (Recovery).*

[![Supplementary video: example interactions from the dataset (click to watch on the project page)](docs/static/images/video_poster.jpg)](https://irl.tech.cornell.edu/successive-robot-failure/#video)

*Supplementary video, reproduced with permission from Liu et al. (2025). Click to watch on the project page.*

## Overview

When robots make mistakes in interaction, users react, and those reactions are a signal the robot can monitor. We train cross-user models (tested on participants the model has never seen, N = 24) on three tasks:

1. **Detection**: is an error underway?
2. **Stage**: which of the three errors is it?
3. **Recovery**: is the user in the phase after the robot's acknowledgment?

## Main results

Macro-F1 over seconds of interaction, mean over five participant-disjoint folds.

| Task | Best configuration | F1 | AUC |
|---|---|---|---|
| Detection | Random forest; face + pose + utterance content + Gemini 3072-D (video+audio) | 0.789 | 0.853 |
| Stage (absolute features) | SGD; face + utterance content | 0.469 | 0.695 |
| Stage (relative features) | Random forest; pose + Gemini 256-D, change relative to the user's own earlier behavior | 0.631 | 0.845 |
| Recovery (error vs. recovery) | Random forest; face + acoustic + pose + Gemini 128-D (video+audio) | 0.735 | 0.847 |
| Recovery (survey / error / recovery) | Random forest; face + acoustic + pose + Gemini 768-D (video+audio) | 0.682 | 0.836 |

- **Detection generalizes, and no representation is decisive.** Face alone reaches 0.735, a pretrained video embedding 0.779, the best fusion 0.789. The choice is about extraction cost, latency and privacy, not accuracy.
- **Stage is hard from absolute behavior, and readable from change.** Describing the same features as change relative to the user's own earlier behavior raises stage identification from 0.46 to 0.62 on identical windows, and the gain survives controls for the session's fixed structure.
- **Repair does not reset the user.** Recovery is almost never mistaken for pre-failure behavior, but 32% of recovery seconds are read as ongoing error. For the median participant it takes 5 s after the acknowledgment before a model reads them as recovered.

## Where the code is

| What | Where |
|---|---|
| Feature extraction and 100 fps alignment | [preprocessing/](preprocessing/) |
| Gemini audio-visual embeddings | [preprocessing/embeddings/](preprocessing/embeddings/) |
| Detection and stage sweeps (paper Table 2) | [training/detection/](training/detection/) |
| Recovery sweeps (Table 3) | [training/recovery/](training/recovery/) |
| Relative-feature models and controls (Table 6) | [training/hierarchical_escalation/](training/hierarchical_escalation/) |
| Result tables, confusion matrices, recovery delay (Tables 4, 5, 7) | [training/analysis/](training/analysis/), [analysis_results/](analysis_results/) |

The [detailed README](HRI27/README.md) describes the dataset, inputs and evaluation, and maps every table in the paper to the script and the result file behind it.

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

---

## Earlier papers that share this code

This repository also holds the code of two earlier papers on the same dataset: ["I'm Done": Describing Human Reactions to Successive Robot Failure](HRI25_LBR/README.md) (HRI 2025 LBR, the user study) and [Training Models to Detect Successive Robot Errors from Human Reactions](NERC25/README.md) (NERC 2025, per-user models). Their READMEs have details and BibTeX.

---

## Repository layout

```
HRI27/              detailed README for this paper
NERC25/, HRI25_LBR/ earlier papers on the same dataset
preprocessing/      feature extraction, labels, interpolation, curated features, embeddings
training/           model code (see training/README.md)
analysis_results/   result tables built from the W&B sweeps
data/               empty skeleton: where the training scripts expect the datasets
docs/               project page (GitHub Pages)
```

Each folder has its own README: [preprocessing](preprocessing/README.md), [training](training/README.md), [analysis_results](analysis_results/README.md), [data](data/README.md).

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Sweeps are tracked with [Weights & Biases](https://wandb.ai): run `wandb login` first. The embedding scripts read a Gemini API key from the `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) environment variable. No keys are stored in this repository.

## Data and privacy

This repository contains **code and aggregate results only**. Result tables with one row per participant are kept out of it as well. Recordings, audio, transcripts, per-frame features and embeddings of study participants are not included and must not be committed (the [.gitignore](.gitignore) blocks them). The data were collected under an exempt IRB protocol at Cornell University; see [data/README.md](data/README.md) for the expected layout and how to ask about access.

The only participant footage here is the paper's teaser figure and the supplementary video on the project page, both reproduced with permission from Liu et al. (2025).

## License and contact

Code is released under the [MIT License](LICENSE). Questions: open an issue, or contact Maria Teresa Parreira (contact details are in the paper).

We thank Sukruth Gowdru Lingaraju for help in collecting the original dataset and Rei Lee for lending a NodBot.
