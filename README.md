# BADRobotsIRL: human reactions to successive robot failure

Code for a line of work on what people do when a robot fails them more than once, and on whether a robot can read those reactions. All three papers below use one dataset: a social robot (HelperBot, a NodBot operated by Wizard-of-Oz) answers "Sorry, I do not understand" to a participant three times in a row before acknowledging them.

| Paper | Venue | Question | Start here |
|---|---|---|---|
| **When at First You Don't Succeed: Detecting Error, Stage, and Recovery in Successive Robot Failure** | HRI 2027 | Can a model read error, error stage and recovery in people it has never seen? | [HRI27/](HRI27/) |
| Training Models to Detect Successive Robot Errors from Human Reactions | NERC 2025 | How well can per-user models detect successive errors? | [NERC25/](NERC25/) |
| "I'm Done": Describing Human Reactions to Successive Robot Failure | HRI 2025 (LBR) | How do people react, and how do reactions change across errors? | [HRI25_LBR/](HRI25_LBR/) |

---

## When at First You Don't Succeed (HRI 2027)

Maria Teresa Parreira, Shannon Liu, Wendy Ju. Cornell University.

[Project page](https://irl.tech.cornell.edu/badrobotsIRL/) · [Paper (ACM DL)](https://doi.org/10.1145/3833868.3874422) · [Supplementary material](docs/static/pdfs/supplementary.pdf) · [Video](https://irl.tech.cornell.edu/badrobotsIRL/#video) · [Detailed README](HRI27/README.md)

![Setup and interaction vignette: a participant tells the robot they have finished a survey; the robot fails to understand three times (Error I, II, III) before acknowledging them (Recovery).](docs/static/images/teaser.jpg)

*Setup and interaction vignette from Liu et al. (2025), adapted with permission. The robot fails to understand the participant three times in succession before acknowledging them.*

We train cross-user models (tested on participants the model has never seen, N = 24) on three tasks:

1. **Detection**: is an error underway?
2. **Stage**: which of the three errors is it?
3. **Recovery**: is the user in the phase after the robot's acknowledgment?

### Main results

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

### Where the code is

| What | Where |
|---|---|
| Feature extraction and 100 fps alignment | [preprocessing/](preprocessing/) |
| Gemini audio-visual embeddings | [preprocessing/embeddings/](preprocessing/embeddings/) |
| Detection and stage sweeps (paper Table 2) | [training/detection/](training/detection/) |
| Recovery sweeps (Table 3) | [training/recovery/](training/recovery/) |
| Relative-feature models and controls (Table 6) | [training/hierarchical_escalation/](training/hierarchical_escalation/) |
| Result tables, confusion matrices, recovery delay (Tables 4, 5, 7) | [training/analysis/](training/analysis/), [analysis_results/](analysis_results/) |

[HRI27/README.md](HRI27/README.md) maps every table in the paper to the script and the result file behind it.

### Citation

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

## Earlier papers in this repository

### Training Models to Detect Successive Robot Errors from Human Reactions (NERC 2025)

Shannon Liu, Maria Teresa Parreira, Wendy Ju. [arXiv:2510.09080](https://arxiv.org/abs/2510.09080)

Per-user (within-participant) LSTM and GRU models for error detection and error-stage classification, across modality combinations and fusion strategies. Details and code pointers: [NERC25/README.md](NERC25/README.md).

### "I'm Done": Describing Human Reactions to Successive Robot Failure (HRI 2025 Late-Breaking Report)

Shannon Liu, Maria Teresa Parreira, Wendy Ju. [doi:10.1109/HRI61500.2025.10974098](https://doi.org/10.1109/HRI61500.2025.10974098)

The user study that produced the dataset, with a codebook of verbal and non-verbal reactions and a statistical analysis of facial, acoustic and pose features across errors. Details, plots and supplementary material: [HRI25_LBR/README.md](HRI25_LBR/README.md).

BibTeX for both is in their READMEs.

---

## Repository layout

```
HRI27/              HRI 2027 paper: detailed README, supplementary material
NERC25/             NERC 2025 paper: README with pointers into training/
HRI25_LBR/          HRI 2025 LBR: README, annotation plots, supplementary material
preprocessing/      feature extraction, labels, interpolation, curated features, embeddings
training/           all model code (see training/README.md for which folder serves which paper)
analysis_results/   result tables built from the W&B sweeps (HRI 2027)
data/               empty skeleton: where the training scripts expect the datasets
docs/               project website (GitHub Pages)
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
