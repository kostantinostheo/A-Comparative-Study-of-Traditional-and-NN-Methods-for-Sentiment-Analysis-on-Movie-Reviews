# Movie Review Sentiment Analysis  
*A Comparative Study of Classical ML, Neural Networks, and BERT*

## Overview
This project explores **binary sentiment analysis** on movie reviews, classifying them as *positive* or *negative*. We conduct a comprehensive comparison between traditional machine learning models, neural networks, and a fine-tuned **BERT** model across two large-scale datasets.

## Datasets
- **IMDb 50K Movie Reviews** (balanced)
- **Rotten Tomatoes Movies & Reviews** (imbalanced, noisier)

Only review text and sentiment labels were used to ensure consistency.

## Models Evaluated
**Traditional ML**
- Logistic Regression  
- Support Vector Machines (SVM)  
- K-Nearest Neighbors (KNN)  
- Naive Bayes  

**Neural Models**
- Feedforward Neural Network (PyTorch)
- Fine-tuned **BERT (bert-base-uncased)**

## Methodology Highlights
- Text preprocessing and exploratory data analysis  
- Sentence embeddings using **Sentence-BERT**
- Dimensionality reduction with **PCA** and **Autoencoders**
- Outlier detection via **Isolation Forest**
- Hyperparameter tuning using **Optuna**
- Evaluation with **F1-score** and **AUC**

## Key Results
- **BERT** consistently achieved the highest performance on both datasets  
- **SVM** was the strongest traditional classifier  
- PCA proved to be a strong and efficient baseline  
- Performance dropped on Rotten Tomatoes due to imbalance and noise, highlighting real-world challenges

## Conclusion
Pre-trained transformer models significantly outperform classical approaches in sentiment analysis, especially on complex and imbalanced data. However, simpler models remain competitive when efficiency and interpretability are priorities.

---

📄 *For full details, experiments, and results, see the accompanying report.*
