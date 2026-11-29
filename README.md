
## Achievements — WiDS Datathon 2025

- **Global Rank: 6**
- **Student Team Rank: 1**
- **Team: KLE_DataStormers**
- **Institution: KLE Technological University, India**

## Model Performance

| Prediction Task | Model | Evaluation Strategy | F1-Score |
|---|---|---|---:|
| ADHD Prediction | XGBoost | 80/20 Train-Validation Split | 0.8584 |
| Biological Sex Prediction | LightGBM Ensemble | 5-Fold Stratified Cross-Validation | 0.5957 |

## Competition Leaderboard Performance

| Metric | Public Leaderboard | Private Leaderboard |
|---|---:|---:|
| Competition Score | 0.76033 | 0.81245 |
| Global Rank | 156 | 6 |

The final submission combined XGBoost-based ADHD predictions
with LightGBM ensemble-based biological sex predictions,
achieving Global Rank 6 on the private leaderboard.

## Key Technical Highlights

- Multimodal integration of fMRI-derived functional connectivity,
  behavioral assessments and demographic metadata.
- XGBoost-based ADHD classification.
- LightGBM ensemble using three random seeds (42, 2025, 777).
- Principal Component Analysis retaining 99% of variance.
- Five-fold stratified cross-validation.
- F1-based classification threshold optimization.
- Gain-based feature importance analysis.

## Healthcare Relevance

This project investigates the application of machine learning
to neurodevelopmental research, exploring relationships between
functional brain connectivity, behavioral characteristics,
ADHD outcomes and biological sex.

The framework demonstrates the potential of multimodal machine
learning in computational neuroscience and healthcare research.
It is a research prototype, not a clinically validated
diagnostic system.
