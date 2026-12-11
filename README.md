# Run-Condition-Robust Anomaly Selection for CMS Level-1 Trigger Systems

An experimental machine learning research project investigating the robustness of anomaly detection and event selection in the CMS Level-1 trigger environment at CERN.

## Overview

The Large Hadron Collider (LHC) produces an enormous volume of collision data. Since it is not possible to permanently store every collision event, trigger systems are responsible for selecting potentially interesting events for further analysis.

Machine learning-based anomaly detection offers a way to identify unusual events that may be overlooked by conventional selection methods. However, an anomaly detector must also operate reliably under changing data-taking conditions and within strict event-selection constraints.

This project investigates the robustness of anomaly selection in the CMS Level-1 trigger environment, with particular attention to threshold calibration and background acceptance across different data-taking conditions.

## Research Question

Can anomaly-selection threshold calibration improve the stability of CMS Level-1 anomaly detection across different data-taking conditions while maintaining sensitivity to simulated anomalous events at a fixed background acceptance rate?

## Research Objectives

- Explore and understand the publicly available CMS Level-1 trigger anomaly detection dataset.
- Establish a baseline anomaly-detection approach.
- Evaluate anomaly-selection performance using real zero-bias collision data and simulated samples.
- Investigate changes in anomaly scores and background acceptance across available data-taking conditions.
- Study threshold calibration under a fixed background acceptance constraint.
- Evaluate the impact of calibration on the detection efficiency of different simulated anomaly categories.

## Dataset

This project uses the **CMS Level-1 Trigger Anomaly Detection Dataset**.

**Sources:**

- [CERN Open Data / Hugging Face Dataset](https://huggingface.co/datasets/CERN/anomaly_detection_cmsl1t)
- [Zenodo Dataset Record](https://doi.org/10.5281/zenodo.21787779)

The dataset contains approximately 35.9 million events:

| Data category | Number of events |
|---|---:|
| Real zero-bias events | 20,887,636 |
| Simulated normal background | 2,000,000 |
| Simulated anomalies | 13,012,931 |
| **Total** | **35,900,567** |

The simulated anomaly samples represent different physics scenarios. They are used to evaluate detection performance and must not be interpreted as real discoveries of new physics.

The dataset is provided in Parquet format and includes predefined data partitions.

## Proposed Methodology

The research will proceed through the following stages:

1. **Data Exploration:** Inspect the dataset structure, event features, partitions and available run information.
2. **Preprocessing:** Prepare relevant event-level features and establish appropriate data splits.
3. **Baseline Modelling:** Implement and evaluate a baseline anomaly-detection method.
4. **Robustness Evaluation:** Investigate how anomaly scores and selection performance change across available data-taking conditions.
5. **Threshold Calibration:** Evaluate calibration strategies under a fixed background acceptance constraint.
6. **Comparative Analysis:** Compare baseline and calibrated selection strategies using anomaly efficiency, background acceptance and stability metrics.

The final experimental design will depend on the verified dataset structure and available metadata.

## Evaluation Criteria

The evaluation will focus on:

- Background acceptance rate.
- Anomaly detection efficiency.
- Performance across different simulated anomaly categories.
- Stability across available data-taking conditions.
- Threshold sensitivity and calibration behaviour.
- Computational requirements of the proposed approach.

## Technology Stack

- **Language:** Python
- **Data Processing:** Pandas, NumPy, PyArrow
- **Machine Learning:** Scikit-learn, PyTorch
- **Data Analysis:** Matplotlib, Seaborn
- **Development Environment:** Google Colab / Kaggle
- **Version Control:** Git and GitHub

## Repository Structure

```text
cms-trigger-anomaly-robustness/
│
├── README.md
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_baseline_model.ipynb
│   ├── 04_robustness_evaluation.ipynb
│   └── 05_threshold_calibration.ipynb
│
├── src/
│   ├── data_loader.py
│   ├── preprocessing.py
│   ├── models.py
│   ├── calibration.py
│   └── evaluation.py
│
├── results/
│   ├── figures/
│   └── metrics/
│
├── reports/
│
└── requirements.txt
```

## Project Status

**Status:** Research and implementation in progress.

The initial phase focuses on dataset exploration, baseline development and the definition of a reproducible evaluation protocol. Experimental results and conclusions will be added as the research progresses.

## Scientific Scope and Limitations

This project is an independent research prototype using publicly available CMS data.

It does not represent an officially deployed CMS trigger system, and its results should not be interpreted as evidence of new physics discoveries.

Real collision data and simulated anomaly samples have different scientific roles. Results will be reported with this distinction maintained throughout the analysis.

## References

- [CMS Level-1 Trigger Anomaly Detection Dataset](https://doi.org/10.5281/zenodo.21787779)
- [CMS Open Data Portal](https://opendata.cern.ch/)
- [DecADe: Decorrelation for Anomaly Detection](https://arxiv.org/abs/2508.10224)
- [CMS Machine Learning and Trigger Research](https://cms-results.web.cern.ch/cms-results/public-results/publications/MLG-25-001/)

---

*This repository documents an ongoing research investigation. The methodology, implementation and conclusions may evolve as experimental results become available.*

