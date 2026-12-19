<div align="center">

# Freelance Projects in Data Science

**Selected data science and machine learning projects delivered as freelance collaborations by Willian Pina.**

Two case studies: optimization of a convolutional neural network for CIFAR-100 image
classification, and an analysis of the global and UK renewable energy market with
forecasts to 2030, prepared for the Blockchain Climate Institute (BCI).

[![Projects: 2](https://img.shields.io/badge/projects-2-0D9488?style=flat-square)](#2-project-index)
[![Areas: Deep Learning · Energy Analytics](https://img.shields.io/badge/areas-Deep%20Learning%20%C2%B7%20Energy%20Analytics-1E293B?style=flat-square)](#2-project-index)
[![Stack: Python · TensorFlow](https://img.shields.io/badge/stack-Python%20%C2%B7%20TensorFlow-0F172A?style=flat-square)](#3-repository-structure)
[![License: MIT](https://img.shields.io/badge/license-MIT-334155?style=flat-square)](LICENSE)

[Project index](#2-project-index) ·
[Repository structure](#3-repository-structure) ·
[Machine Learning Optimization](#4-machine-learning-optimization-cnn-on-cifar-100) ·
[Renewable Energy Analytics](#5-renewable-energy-analytics)

</div>

---

## Contents

1. [Overview](#1-overview)
2. [Project index](#2-project-index)
3. [Repository structure](#3-repository-structure)
4. [Machine Learning Optimization: CNN on CIFAR-100](#4-machine-learning-optimization-cnn-on-cifar-100)
5. [Renewable Energy Analytics](#5-renewable-energy-analytics)
6. [License](#6-license)

---

## 1. Overview

This repository presents freelance projects in data science in which Willian Pina
collaborated. Each project is stored in its own folder with the analysis notebook and the
supporting data, models or reference documents.

| Item | Value |
| --- | --- |
| Author | Willian Pina |
| Number of projects | 2 |
| Main language | Python (Jupyter notebooks) |
| Domains | Deep learning model optimization; renewable energy market analytics |
| License | [MIT](LICENSE) |

Metrics and findings quoted below come from the notebooks stored in this repository and
from the previous version of this README.

---

## 2. Project index

| # | Case / domain | Problem | Technical approach | Deliverable |
| ---: | --- | --- | --- | --- |
| 1 | [Machine Learning Optimization](#4-machine-learning-optimization-cnn-on-cifar-100) · Computer vision | Improve a weak CNN on CIFAR-100 beyond 44% accuracy within 15 training epochs on GPU | Architecture refinement, Snapshot Ensemble, Keras Tuner (Hyperband) hyperparameter search · TensorFlow | [Notebook](<ML Model Optimization/FINAL_PROJECT23_V1.ipynb>) · [HTML](<ML Model Optimization/FINAL_PROJECT23_V1.html>) · [PDF](<ML Model Optimization/FINAL_PROJECT23_V1.pdf>) |
| 2 | [Renewable Energy Analytics](#5-renewable-energy-analytics) · Energy market, sustainability | Briefing for BCI leadership on global and UK wind and solar trends, forecasts to 2030 and country grouping | Statistical analysis and visualization, time series forecasting, K-means clustering, data quality assessment · pandas, statsmodels, scikit-learn | [Notebook](<Energy Market Data Analysis/energy-market-data-analysis_version2.ipynb>) · [BCI notes (PDF)](<Energy Market Data Analysis/BCI_Notes.pdf>) |

---

## 3. Repository structure

| Path | Content |
| --- | --- |
| [ML Model Optimization/](<ML Model Optimization>) | `FINAL_PROJECT23_V1.ipynb`, `.html` and `.pdf` versions; saved models in `models/` and `snapshots/`; Keras Tuner trials in `my_dir/cifar100_kt/`; dev container configuration |
| [Energy Market Data Analysis/](<Energy Market Data Analysis>) | `energy-market-data-analysis_version2.ipynb`; `BCI_Notes.pdf`; raw UN data in `raw_data/` and `DOWNLOADED/`; combined data in `data/`; dev container configuration |
| [LICENSE](LICENSE) | MIT License |

Both project folders include a `.devcontainer.json` based on the `nvcr.io/nvidia/tensorflow:23.10-tf2-py3` image with GPU access.

---

## 4. Machine Learning Optimization: CNN on CIFAR-100

### Problem

Analyze and improve a weak convolutional neural network provided in `FinalProj23.ipynb`,
exceeding a baseline accuracy of 44% on CIFAR-100 within 15 training epochs, using a GPU.
CIFAR-100 contains 32 × 32 color images in 100 classes; 10% of the data is reserved for
validation. The evaluation also considers the accuracy of the best and worst-performing classes.

### Approach

| Stage | Description |
| --- | --- |
| Baseline evaluation | Run the provided CNN to establish baseline performance, including best-class and worst-class accuracy |
| Architecture refinement | CNN with three convolutional blocks using pre-activation batch normalization, MaxPooling and Dropout with rates increasing with depth; larger filters in the first convolutional layer; dense layers and softmax output for 100 classes |
| Training setup | Sparse categorical cross-entropy, Adam optimizer, ModelCheckpoint, EarlyStopping and LearningRateScheduler callbacks, 15 epochs |
| Snapshot Ensemble | Custom callback that saves model snapshots at intervals and applies a cyclical learning rate schedule |
| Hyperparameter tuning | Keras Tuner Hyperband over number of filters, dense units, dropout rate, learning rate and activation functions (`relu`, `leaky_relu`, `tanh`) |

### Results

| Result | Value | Source |
| --- | ---: | --- |
| Target accuracy | 44% within 15 epochs | Notebook |
| Final test accuracy (Snapshot Ensemble approach) | **45.07%** | Notebook |
| Test accuracy after Hyperband tuning | 37.96% | Notebook |
| Baseline best-class accuracy (class ID 17) | 0.87 | Notebook output |
| Baseline worst-class accuracy (class ID 55) | 0.0 | Notebook output |

The notebook reports that Snapshot Ensembling improved the accuracy of the worst class
(ID 55), and discusses signs of overfitting in the baseline and tuned models.

Deliverables: [FINAL_PROJECT23_V1.ipynb](<ML Model Optimization/FINAL_PROJECT23_V1.ipynb>) · [HTML version](<ML Model Optimization/FINAL_PROJECT23_V1.html>) · [PDF version](<ML Model Optimization/FINAL_PROJECT23_V1.pdf>)

---

## 5. Renewable Energy Analytics

### Problem

Briefing assigned by the Director of Research (Finance) (DRS1) for the Director-General (DG)
of the Blockchain Climate Institute (BCI), to support blockchain-based technical assistance
projects. The analysis uses the UNSD Energy Statistics Database and the UNSD Annual
Questionnaire on Energy Statistics, covering 1990 to 2021.

### Objectives

1. Identify global trends in wind and solar energy production and the leading countries.
2. Examine trends in the UK energy market and significant shifts in energy categories and flows.
3. Forecast wind and solar production globally and in the UK up to 2030.
4. Group countries by energy mix with clustering.
5. Assess data quality and extract insights for stakeholders.

### Approach

| Objective | Method |
| --- | --- |
| Global and UK trends | Statistical analysis and data visualization |
| Forecasts to 2030 | Time series analysis and predictive modeling |
| Country grouping | K-means clustering, number of clusters assessed with the elbow method |
| Data quality | Assessment of dataset quality and potential biases |

### Findings recorded in the notebook

- **Global trends:** solar and wind production increased over the period; wind shows fluctuations but an overall positive trend.
- **United Kingdom (2016–2020):** solar production grew gradually, while wind production grew more strongly and steadily.
- **Forecasts to 2030:** continued growth for solar and wind, with a more pronounced increase for wind, especially globally.
- **Clustering:** the elbow method supports three clusters. Most countries fall into Cluster 0 (lower wind and solar production); Cluster 1 includes China and the United States; Cluster 2 includes Germany, India, Italy, Japan and Spain.
- **UK categories:** categories related to fuelwood and vegetal waste, including household consumption, show significant increases.
- **Leading countries in 2021:** the notebook lists Thailand, Argentina and Kazakhstan as the top three for solar, and Argentina, Uruguay and Thailand as the top three for wind, within the subset covered by the dataset.

### Contributions

- Briefing notes for the DRS1 and DG meetings, focused on sustainable finance project concepts.
- Interactive dashboard of energy trends and predictions.
- Strategic recommendations for blockchain-based project development.

Deliverables: [energy-market-data-analysis_version2.ipynb](<Energy Market Data Analysis/energy-market-data-analysis_version2.ipynb>) · [BCI_Notes.pdf](<Energy Market Data Analysis/BCI_Notes.pdf>) · [Project folder](<Energy Market Data Analysis>)

---

## 6. License

This repository is distributed under the [MIT License](LICENSE).

<div align="center">

<sub>Freelance Projects in Data Science · Willian Pina</sub>

</div>
