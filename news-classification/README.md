# Multiclass News Classification Using Deep Learning

## Project Overview

This project explores deep learning and natural language processing techniques to automatically classify news articles into 41 categories using their headlines and short descriptions.

The objective is to evaluate and compare neural network architectures while addressing challenges such as class imbalance, semantic overlap between categories, and computational efficiency.

## Dataset

- HuffPost News Category Dataset
- 200,349 cleaned news articles
- 41 news categories

## Modeling Techniques

- Baseline embedding model with average pooling
- Bidirectional Long Short-Term Memory (BiLSTM)
- Pretrained DistilBERT
- Transfer learning and partial fine-tuning
- Dropout regularization
- Hyperparameter experimentation

## Model Evaluation

The models were evaluated using accuracy, macro F1-score, and weighted F1-score, with macro F1 selected as the primary metric due to class imbalance.

### Best Model: Partially Fine-Tuned DistilBERT

| Evaluation Metric | Test Performance |
|---|---:|
| Accuracy | 57.23% |
| Macro F1-score | 0.4978 |
| Weighted F1-score | 0.5879 |

## Key Findings

- Pretrained contextual language representations improved classification performance.
- Partial fine-tuning achieved the strongest validation macro F1-score among the evaluated models.
- Semantically overlapping categories and class imbalance remained significant challenges.

## Business Applications

- Automated content categorization
- Personalized content recommendations
- Improved article discovery
- Reduced manual editorial effort
- Digital content management

## Academic Background

Machine Learning Final Project (DX703)

Master of Science in Data Science — Boston University, Fall 2026.

**Author:** Afeefa Naaz
