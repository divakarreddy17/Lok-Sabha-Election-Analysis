# Lok Sabha Election Analysis

I compared three classifiers on 2,263 Lok Sabha records to study how candidate attributes and recorded vote totals relate to election results.

![Aggregate project results](figures/results.svg)

## What the models measure

The source file contains 2,263 records, including 539 marked as winners. The notebook explores constituencies, parties, candidate attributes and votes. It cleans categorical and financial fields, transforms numeric features and compares three classifiers on a 70/30 split.

| Model | Recorded test accuracy |
|---|---:|
| Logistic regression | 88.96% |
| Decision tree | 92.98% |
| Random forest | 94.48% |

The model inputs include final vote totals and vote shares, which are unavailable before voting. These results describe retrospective classification. They cannot measure pre-election forecasting performance. A prospective study would also need training-only transformations and a holdout from a later election.

## Reproduce locally

Open the [Python notebook](notebooks/lok_sabha.ipynb). Use the original 19-column `data/LS_2.0.csv` with the WINNER target and original multi-line headers. Use the full file rather than the 86-row sample. In an isolated Python 3.11 environment run `python -m pip install -r requirements.txt` and `python -m jupyterlab` from the repository root.

The notebook drops incomplete records before modelling. Results depend on source coverage, category coding and random model initialization.

## Data handling

Figures and summaries reflect the original recorded analysis. This repository contains source code and aggregate results only. Raw records and saved execution outputs are excluded. Run privately and review generated files before sharing.
