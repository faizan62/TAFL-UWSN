# TAFL-UWSN

GitHub-ready reference implementation of **TAFL-UWSN: A Trust-Aware Federated Learning Framework for Securing Underwater Sensor Networks**.

This code implements the pipeline described in the manuscript:
- UNSW-NB15 preprocessing with median / most-frequent imputation, z-score normalization, and one-hot encoding.
- Dirichlet non-IID client partitioning.
- Lightweight MLP for binary intrusion detection.
- Malicious clients with label-flipping and scaled-update poisoning.
- Dynamic trust scoring using local validation accuracy, model-update deviation, and behavioral reliability.
- Exponential trust smoothing and trust-threshold client filtering.
- TAFL trust-weighted aggregation, FedAvg, and coordinate-wise Trimmed Mean baselines.
- Accuracy, AUC, false-positive rate, participation rate, communication overhead, and energy tracking.
- Plot generation for the figures described in the paper.

## Install

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Run

```bash
python -m tafl.scripts.run_experiments   --data /path/to/UNSW_NB15_training-set.csv   --output ./results
```

The runner preprocesses the dataset, creates non-IID client partitions, runs FedAvg, Trimmed Mean, and TAFL, sweeps malicious-client ratios, and saves metrics and figures under `results/`.

## Notes on alignment with the paper

The manuscript text specifies the method structure clearly, but several numeric symbols were not recoverable from the DOCX equation export. This implementation therefore follows the paper's stated design exactly while placing the tunable constants in `src/tafl/config.py`.

Defaults reflect the manuscript and its surrounding text:
- 100 federated rounds
- 1 local epoch per round
- batch size 256
- AdamW optimizer
- strong non-IID partitioning with Dirichlet alpha 0.3
- malicious-ratio sweep from 0.0 to 0.4
