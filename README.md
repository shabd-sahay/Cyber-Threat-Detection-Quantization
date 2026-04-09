# Efficient Text-Based Cyber Threat Detection using Data Analytics and Low-Bit Quantization

## Overview
This project builds an end-to-end NLP pipeline for cyber threat detection and optimizes it using low-bit quantization. It compares traditional machine learning approaches with transformer-based models and demonstrates how quantization enables efficient deployment without significant performance loss.

## Objective
To develop a high-accuracy cyber threat detection system and optimize it for real-world deployment by reducing model size and inference cost while preserving performance.

## Workflow (2-Month Development Timeline)

This project was developed over approximately 2 months, following a structured pipeline from data processing to model optimization and deployment-focused evaluation.

### Phase 1: Dataset Preparation (Week 1)
Collected and analyzed a text-based cyber threat dataset (~19k samples).  
Set up binary classification:
- 0 → Benign  
- 1 → Threat  

Removed duplicates and invalid entries and verified class imbalance (~82% benign, ~18% threat).

Output: Clean raw dataset ready for processing

### Phase 2: Data Preprocessing (Week 1–2)
- Lowercasing text  
- Removal of punctuation and special characters  
- Tokenization and stopword removal  
- Minimal preprocessing for BERT to preserve context  

Why this matters: Improves signal quality while maintaining meaningful patterns for NLP models  

Output: Cleaned and normalized text data

### Phase 3: Exploratory Data Analysis (Week 2)
- Analyzed class distribution and imbalance  
- Studied text length variations  
- Identified frequent keywords in threat vs benign samples  

Insight: Dataset imbalance significantly impacts threat detection  

Output: Data insights guiding model design

### Phase 4: Baseline Modeling (Week 3)
- Feature extraction using TF-IDF (max_features=5000)  
- Trained Logistic Regression and Naive Bayes  

Observation: Fast but poor threat detection (recall ≈ 0.35)  

Output: Baseline FP32 model and evaluation metrics

### Phase 5: Deep Learning Model (Week 4–6)
- Fine-tuned DistilBERT for classification  
- Tokenized text using Hugging Face tokenizer  
- Trained using PyTorch Trainer API  

Result:
- Accuracy: ~95%  
- Threat Recall: 0.87  

Output: High-performance FP32 model

### Phase 6: Model Optimization via Quantization (Week 7)
- Applied dynamic INT8 quantization  
- Converted FP32 → INT8  

Goal: Improve efficiency without sacrificing performance  

Result:
- Accuracy: 95% → 94%  
- Model size reduced by ~3–4×  
- Faster inference  

Output: Optimized INT8 model

### Phase 7: Performance Comparison (Week 8)
Compared:
- TF-IDF vs BERT (FP32) vs BERT (INT8)  
- Accuracy, Precision, Recall, F1-score  
- Model size and efficiency  

Key finding:
Quantization enables deployment of deep learning models by reducing computational cost with minimal accuracy loss.

## Final Outcome
An efficient cyber threat detection system that:
- Achieves high accuracy using BERT  
- Detects threats effectively  
- Is optimized for deployment using quantization  

## Dataset
- ~19k samples  
- Binary classification (benign vs threat)  
- Real-world-like cyber text data  

## Feature Extraction
TF-IDF vectorization (baseline) for classical ML models.

## Models
Baseline: TF-IDF + Logistic Regression  
Deep Learning: DistilBERT  

## Results

| Model        | Accuracy | Precision (Threat) | Recall (Threat) | F1 Score |
|-------------|---------|-------------------|----------------|---------|
| TF-IDF + LR | 87%     | 0.84              | 0.35           | 0.49    |
| BERT FP32   | 95%     | 0.86              | 0.87           | 0.86    |
| BERT INT8   | 94%     | 0.88              | 0.79           | 0.83    |

## Quantization
Applied dynamic INT8 quantization to reduce model size by ~3–4× while maintaining near-original accuracy and improving inference efficiency.

## Key Findings
- Classical models struggle with minority threat detection  
- BERT significantly improves recall and overall performance  
- Quantization balances accuracy and efficiency  

## Conclusion
This project shows that while deep learning models provide high accuracy, quantization is essential to make them efficient and deployable. A practical system must balance accuracy, speed, and resource usage.

## Tech Stack
Python, PyTorch, Transformers, Scikit-learn, Pandas, NumPy

## Future Work
- INT4 quantization and QAT  
- Real-time deployment  
- Improved handling of class imbalance  
- Model distillation  

## Authors
Shabd Sahay  
M.Tech AI, IIIT Bhopal  

Asba Ismail Thakur  
M.Tech AI, IIIT Bhopal  