# Data Directory

This directory is an **empty skeleton**: it shows where the training scripts expect the datasets, but the datasets themselves are not in this repository.

## Data access and privacy

The recordings, audio, transcripts, per-frame features and embeddings come from study participants and were collected under an exempt IRB protocol at Cornell University. They are **not public and must never be committed here**: the repository's [.gitignore](../.gitignore) blocks audio, video, CSV, NumPy and pickle files for that reason. If you are interested in the data for research, contact the authors (contact details are in the papers).

If you work in this repository with the data on disk:

- keep the data inside `data/` (ignored), or outside the repository;
- do not force-add (`git add -f`) anything that is derived from a single participant's recording;
- aggregate result tables (scores per model, confusion matrices) are fine to commit.

## Layout expected by the scripts

Generate the datasets with [../preprocessing/](../preprocessing/README.md), or copy them into the subdirectories below.

## Directory Structure

| Directory | Contents
|---|---
| `raw/` | Pre-interpolation datasets (`all_participants_0_3.csv`, merged features)
| `interpolated/` | 100fps interpolated datasets (`allparticipants_100fps.csv`, `curated_features_v5_100fps.csv`, etc.)
| `feature_sets/` | Derived feature sets (rf, selectkbest, curated, catch22, tsfresh)
| `embeddings/` | CLIP text embeddings + cosine similarity
| `individual/` | Per-modality feature CSVs (audio, facial, pose with norm/pca variants)
| `pose/` | Per-participant pose keypoint CSVs

## Key Files

### `interpolated/`
- `allparticipants_100fps.csv` — full feature set (92 features) at 100fps
- `curated_features_v5_100fps.csv` — curated feature set (31 features) at 100fps

### `feature_sets/`
- `rf_allparticipants_100fps.csv` — random forest selected features
- `select_k_best_allparticipants_100fps_binary_label.csv` — SelectKBest for binary
- `select_k_best_allparticipants_100fps_multiclass_label.csv` — SelectKBest for multiclass

### `embeddings/`
- `clip_text_embeddings_pca.csv` — PCA-reduced CLIP text embeddings
- `clip_text_cosine_similarity.csv` — CLIP cosine similarity features
