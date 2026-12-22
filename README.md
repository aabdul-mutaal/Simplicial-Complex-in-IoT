# Temporal Simplicial Complexes for Anomaly Detection in IoT and High-Temporal-Inertia Systems

**Authors:** Abdul Mutaal (`amutaa1@lsu.edu`), David Zhong (`dzhong1@lsu.edu`)  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aabdul-mutaal/Simplicial-Complex-in-IoT/blob/main/Simplicial_Complex_in_IoT.ipynb)

## Repository Contents
- **[`Simplicial_Complex_in_IoT.pdf`](./Simplicial_Complex_in_IoT.pdf)** — Full 10-page research report detailing the 2-simplicial complex formulation, Hodge Laplacians, 2-channel circulation cochains, 5-seed benchmark of 26 model entries (24 baselines/controls plus `TSNN-V2` and `TSNN-V3`) across 10 IoT and high-temporal-inertia dataset slices (9 non-degenerate for `AP`), verified local SHA-256 provenance (`CSV.zip`, `train_test_network.csv`, Beijing `data.csv`/`test.csv`), 7-variant structural ablations, robustness and $|V|=6\dots 50$ scalability tables, parity check (`1.0000`), Friedman ($\chi^2 = 141.54$, $p = 4.97 \times 10^{-26}$) / Wilcoxon ($W = 7.0$, $p = 0.0742$) statistical tests, and Pareto tradeoff analysis.
- **[`Simplicial_Complex_in_IoT.ipynb`](./Simplicial_Complex_in_IoT.ipynb)** — Reproducible PyTorch / `TopoNetX` / `TopoModelX` implementation running all 10 datasets with leakage-free train-only scaling and thresholding, model training across 5 seeds, ablations, robustness/scalability sweeps, evaluation metrics, and CSV/JSON artifact export.
