
# WiDS Datathon 2025 — ADHD and Biological Sex Prediction


## Achievements — WiDS Datathon 2025

- **Global Rank 6**
- **First Place Among Student Teams**
- **Team:** KLE_DataStormers
- **Institution:** KLE Technological University, India

### Competition Leaderboard Performance

| Metric | Public Leaderboard | Private Leaderboard |
|---|---:|---:|
| Competition Score | 0.76033 | 0.81245 |
| Global Rank | 156 | 6 |

The final submission combined XGBoost-based ADHD prediction
with LightGBM ensemble-based biological sex prediction,
achieving Global Rank 6 and first place among student teams
in the WiDS Datathon 2025.

The improvement from the public to the private leaderboard
demonstrates strong performance on unseen evaluation data.

## Project Overview

This project explores the application of multimodal machine learning to predict Attention-Deficit/Hyperactivity Disorder (ADHD) outcomes and biological sex using functional brain connectivity features, behavioral assessments, and demographic metadata.

Developed as part of the Women in Data Science (WiDS) Datathon 2025, the project investigates the relationship between brain connectivity, behavioral characteristics, and neurodevelopmental conditions through data-driven predictive modeling.

The framework incorporates two specialized machine learning pipelines using XGBoost and LightGBM.

## Objectives

- Predict ADHD outcomes using neuroimaging and behavioral data.
- Predict biological sex using functional brain connectivity and metadata.
- Explore multimodal feature integration.
- Identify influential behavioral and neuroimaging features.
- Develop robust machine learning pipelines for healthcare research.

## Dataset

The project utilizes the WiDS Datathon 2025 dataset, comprising:

- fMRI-derived functional connectome features
- Quantitative metadata
- Categorical metadata
- Behavioral assessment scores
- Demographic information
- ADHD outcome labels
- Biological sex labels

## Methodology

### 1. ADHD Prediction — XGBoost

The ADHD prediction pipeline integrates behavioral, demographic, and functional connectivity features using an XGBoost classifier.

#### Data Preprocessing

- Multimodal data integration
- Missing value imputation
- IQR-based outlier clipping
- Numerical feature standardization
- Categorical feature encoding
- Feature preparation and selection

#### Model Development

- XGBoost binary classification
- Gradient-boosted decision trees
- Hyperparameter configuration
- Probability-based prediction
- Gain-based feature importance analysis

### 2. Biological Sex Prediction — LightGBM

The biological sex prediction pipeline employs an ensemble-based machine learning approach to capture patterns within high-dimensional functional connectivity data.

#### Data Preprocessing

- Integration of functional connectomes and metadata
- One-hot encoding of categorical variables
- Numerical feature standardization
- Principal Component Analysis (PCA)
- Dimensionality reduction retaining 99% of variance

#### Model Development

- LightGBM gradient-boosted decision trees
- Five-fold stratified cross-validation
- Multi-seed ensemble learning
- Early stopping
- Classification threshold optimization
- Prediction aggregation across folds and seeds

## Technical Workflow

1. Data collection and integration
2. Exploratory data analysis
3. Data preprocessing
4. Feature engineering
5. Dimensionality reduction
6. Model training
7. Model evaluation
8. Prediction generation
9. Competition submission

## Key Technical Highlights

- Multimodal machine learning
- Neuroimaging data analysis
- High-dimensional feature processing
- Gradient boosting algorithms
- Ensemble learning
- Cross-validation
- Classification threshold optimization
- Feature importance analysis
- Predictive modeling

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming language |
| Pandas | Data processing and manipulation |
| NumPy | Numerical computation |
| Scikit-learn | Preprocessing and model evaluation |
| XGBoost | ADHD prediction |
| LightGBM | Biological sex prediction |
| PCA | Dimensionality reduction |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

## Repository Structure

```text
WiDS-Datathon-2025/
├── ADHD NOTEBOOKS/
│   ├── prepare_data_adhd.py
│   ├── train_adhd.py
│   └── predict_adhd.py
├── SEX NOTEBOOKS/
│   └── sex_lightgbm.py
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/tanujaratan/WiDS-Datathon-2025.git
cd WiDS-Datathon-2025
```

Install the required libraries:

```bash
pip install numpy pandas scikit-learn xgboost lightgbm matplotlib seaborn openpyxl
```

Obtain the dataset through the official WiDS Datathon 2025 competition and configure the dataset paths before executing the scripts.

## Healthcare Relevance

This project demonstrates the application of artificial intelligence and machine learning in computational neuroscience and digital healthcare research.

Potential research applications include:

- Neurodevelopmental disorder research
- Brain connectivity analysis
- Behavioral pattern recognition
- Sex-related differences in ADHD
- Neuroimaging-based predictive modeling
- AI-assisted clinical research
- Data-driven healthcare innovation

The project is intended for research and educational purposes.

## Team — KLE_DataStormers

- Tanuja Dattatraya Ratan
- Gouri Banapurmath
- Ayesha Maniyar
- Michelle Hoolgeri

KLE Technological University, India

## Acknowledgements

Women in Data Science (WiDS) Datathon 2025 for providing the opportunity to explore meaningful healthcare challenges through data science and artificial intelligence.
