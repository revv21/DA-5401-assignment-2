# Mushroom Classification using PCA and Logistic Regression

## Overview
This project applies **Principal Component Analysis (PCA)** and **Logistic Regression** to the classic **Mushroom dataset**.  
The goal is to classify mushrooms as **edible (0)** or **poisonous (1)**, while analyzing the effect of dimensionality reduction on model performance and efficiency.

---

## Dataset
- Dataset: `mushrooms.csv`  
- Features: 22 categorical features (after one-hot encoding → 100+ dimensions)  
- Target: `class` → edible (`e`) or poisonous (`p`)

---

## Workflow
1. **Data Preprocessing**
   - One-hot encoding of categorical features  
   - Standardization using `StandardScaler`  
   - Label encoding of target variable (`class`)  

2. **Model Training**
   - **Baseline Model:** Logistic Regression on standardized features  
   - **PCA Model:** Logistic Regression on PCA-transformed features (95% variance retained)  

3. **Evaluation**
   - Metrics: Accuracy, Precision, Recall, F1-score  
   - Comparison of baseline vs PCA models  
   - Training time measurement  

4. **Visualization**
   - Scatter plots of principal components (PC1 vs PC2, PC1 vs PC3, PC2 vs PC3)  
   - Explained variance ratio of PCA components  

---

## Results

### Baseline Model
- **Accuracy:** 1.00  
- **Training Time:** 0.0375 sec  

### PCA Model (95% variance retained)
- **Accuracy:** 1.00  
- **Training Time:** 0.0139 sec  

### Key Inferences
- Both models achieved **perfect accuracy**.  
- PCA **reduced training time** by lowering feature dimensionality.  
- Dimensionality reduction preserved class separability while improving efficiency.  

---

## Visualizations
- PCA Projection Plots:
  - **PC1 vs PC2**
  - **PC1 vs PC3**
  - **PC2 vs PC3**  
- The plots show **clear separation** between edible and poisonous classes.  

---

## Tech Stack
- **Python 3.10+**  
- Libraries:  
  - `pandas`, `numpy`  
  - `scikit-learn`  
  - `matplotlib`, `seaborn`  


