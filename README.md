# Disaster Tweets Classification (NLP)

Classifies tweets as describing a real disaster or not, for Kaggle's [NLP Getting Started](https://www.kaggle.com/competitions/nlp-getting-started) competition. **Best result: 0.82 F1 on Kaggle with CatBoost.**

## Results

| Model | F1 (validation) | F1 (Kaggle) |
|---|---|---|
| Baseline | 0.743 | 0.755 |
| XGBoost | 0.744 | 0.787 |
| GRU (FastText embeddings) | 0.770 | 0.805 |
| **CatBoost** | **0.794** | **0.819** |

## Approach

1. **Exploratory analysis:** class balance, tweet length, keywords and location.
2. **Feature engineering:** text features such as links, mentions, uppercase ratio and urgency words.
3. **Modeling:** a baseline first, then XGBoost, CatBoost and a GRU network.
4. **Evaluation:** F1 score, because the classes are imbalanced.

## Stack

Python · pandas · NumPy · scikit-learn · XGBoost · CatBoost · TensorFlow/Keras · Matplotlib · Seaborn

## Repository

- `Competencia/visus.ipynb`: exploratory analysis and visualizations
- `Competencia/models/`: one notebook per model
- `Competencia/Informe.pdf`: full report (Spanish)

*Academic project, Data Science course, FIUBA (2025).*
