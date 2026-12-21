# Abnormal heartbeat detection on MIT-BIH (1D CNN)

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
# mitbih-heartbeat-cnn
