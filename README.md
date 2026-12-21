# Abnormal heartbeat detection on MIT-BIH (1D CNN)
1D CNN for abnormal heartbeat (arrhythmia) detection on MIT-BIH: band-pass filter, beat cutting, RR features, 5-model ensemble, tested on unseen patients (inter-patient split). PyTorch, Google Colab.

Ensemble of 5 1D CNNs that classifies heartbeats into N, S, V, F (AAMI classes), tested on 22 unseen patients (DS2).

| Metric | Result |
| --- | --- |
| Accuracy | 0.932 |
| Macro-F1 | 0.553 |
| Normal beats flagged abnormal | 3.3% |
| V recall | 0.955 |
| S recall | 0.265 |

A self-attention variant was also tested; it did not improve the results.

## Run
1. Put `mitdb-1.0.0.zip` (from https://physionet.org/content/mitdb/) in the Drive folder `Colab Notebooks/ECGDataTraning`.
2. Open `ECGDataTraning.ipynb` in Google Colab, choose a GPU runtime, and run the cells in order.

Results are in `results/`.

## Code style

- **Language:** Python 3 with PyTorch. The whole project is one Colab notebook, `ECGDataTraning.ipynb`, run from top to bottom with one cell per step (setup, data preparation, training, saving results, attention variant).
- **Naming:** `snake_case` for functions and variables, `CamelCase` for classes (`BeatNet`, `BeatNetAttn`), `UPPER_CASE` for constants.
- **Formatting:** PEP 8, 4-space indentation, short lines.
- **Reproducibility:** fixed seeds 0 to 4, one per model. Training settings (learning rate, batch size, epochs) are set at the top of the training cell.
- **Paths:** data and results are read from and written to a Google Drive folder, so no absolute paths from a personal computer.
- **Comments:** a short comment above each step saying what it does and why.
