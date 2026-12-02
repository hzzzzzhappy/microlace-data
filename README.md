# MicroLACE explorer data

Public frozen prediction and graph data for the MicroLACE web explorer. This repository distributes the data as versioned GitHub Release assets; large data files are not committed to Git history.

## Download

[Data release — 2026-12-02](https://github.com/hzzzzzhappy/microlace-data/releases/tag/data-2026-12-02)

The release contains `microlace-data.tar.gz` and its SHA-256 checksum file. The archive is about 281 MiB. It expands to about 637 MiB and includes an internal manifest with per-file checksums.

## Contents

- Association and conditional-direction prediction matrices for 7,477 phenotypes and 2,351 microbes.
- 9,806 recorded labelled microbe–phenotype pairs.
- Context graph with 89,123 nodes and precomputed graph buffers/backgrounds.
- Independently trained auxiliary endpoint-attention data. These scores support candidate-mechanism exploration and are separate from the main predictor.

Prediction provenance: existing full50 model, seed 42. Auxiliary-attention provenance: 200 training epochs, seed 42. The data are the existing explorer snapshot; publication did not retrain or replace model outputs.

## Integrity

```text
13e53f5893eb7566ed73835787ee300738b6d84282ca1e6acb3926cee309a36d  microlace-data.tar.gz
```

The release excludes application secrets and training checkpoints.
