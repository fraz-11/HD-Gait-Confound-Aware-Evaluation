# Confound-Aware and Reliability-Centered Evaluation of Gait-Based Huntington’s Disease Classification

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24836388.svg)](https://doi.org/10.5281/zenodo.24836388)

This repository contains the analysis code and experimental outputs supporting a participant-level, confound-aware evaluation of gait-based Huntington’s disease (HD) classification using the PhysioNet Gait in Neurodegenerative Disease Database (GaitNDD).

## Dataset

The study uses GaitNDD version 1.0.0, comprising 64 participant recordings:

- Huntington’s disease: 20
- Healthy controls: 16
- Parkinson’s disease: 15
- Amyotrophic lateral sclerosis: 13

Dataset: https://physionet.org/content/gaitndd/1.0.0/

The original dataset is not redistributed in this repository. Dataset attribution and reuse remain subject to the original PhysioNet license.

## Repository Contents

| File | Description |
|---|---|
| `notebooks/01_Original_Analysis.ipynb` | Original experimental pipeline |
| `notebooks/02_Revision_Analysis.ipynb` | Original pipeline and additional revision analyses |
| `results/HD_Gait_PAPER_Run_Results.zip` | Final original experimental outputs |
| `results/HD_Gait_Major_Revision_Results.zip` | Additional revision outputs |
| `requirements-original.txt` | Original analysis dependencies |
| `requirements-revision.txt` | Revision analysis dependencies |

## Methodology

The primary analysis uses 36 basic temporal gait features, demographic residualization, L2-regularized logistic regression, and 20 repeated nested five-fold cross-validation runs with three-fold inner model selection.

Learned preprocessing, residualization, feature selection, and model tuning are restricted to the relevant training partitions.

Additional analyses examine predictor-set expansion, feature complexity, participant-level prediction reliability, model-family sensitivity, age matching, data quality, laterality, anomalous-record sensitivity, timestamp filtering, and cross-disease evaluation.

## Reproducing the Original Analysis

1. Download `01_Original_Analysis.ipynb`.
2. Open the notebook in Google Colab.
3. Select a CPU runtime.
4. Set `MODE = 'PAPER'`.
5. Execute all cells sequentially.
6. Download the generated experimental results archive.

The notebook obtains the original dataset from PhysioNet.

## Reproducing the Revision Analyses

1. Download `02_Revision_Analysis.ipynb`.
2. Download `results/HD_Gait_PAPER_Run_Results.zip`.
3. Open the notebook in Google Colab using a CPU runtime.
4. Set `RUN_MODE = 'REVISION_ONLY'`.
5. Execute all cells.
6. Upload the original results ZIP when prompted.
7. Download the generated revision results archive.

The `REVISION_ONLY` mode reuses verified original experimental artifacts and performs the additional revision analyses.

Alternatively, `RUN_MODE = 'FULL'` reproduces the original experiments before executing the revision analyses. This requires substantially more computation.

If automatic dataset acquisition fails, provide the official PhysioNet GaitNDD ZIP when requested.

## Computational Environment

Original analysis:

- Python 3.12.13
- NumPy 2.0.2
- pandas 2.2.3
- scikit-learn 1.6.1
- SciPy 1.16.3
- Matplotlib 3.10.0

Revision analysis:

- Python 3.13.18
- NumPy 2.4.6
- pandas 2.2.3
- scikit-learn 1.6.1
- SciPy 1.16.3
- Matplotlib 3.10.0

Both experimental archives contain configuration files, performance summaries, out-of-fold predictions, integrity checks, and SHA-256 manifests.

## Research Scope

This work is a methodological evaluation using a small public gait dataset. It is not an independently validated clinical diagnostic system.

## License

The original analysis code is distributed under the MIT License. The underlying PhysioNet dataset and derived materials remain subject to applicable third-party attribution and reuse requirements.

## Citation

Please cite this repository using the provided citation metadata and the archived Zenodo release.
