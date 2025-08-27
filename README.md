# Day 12: Model Evaluation Metrics (Logistic Regression)

This project demonstrates how to evaluate a **Logistic Regression** model using multiple **classification metrics** such as Accuracy, Precision, Recall, F1-Score, Confusion Matrix, and ROC-AUC.  
We use the **Breast Cancer dataset** from `sklearn.datasets` for binary classification.

---

## 📂 Project Structure

Week2_ML_Basics/
│── Day12_Model_Evaluation_Metrics/
│ ├── data/
│ │ └── day12_breast_cancer.csv # Dataset
│ ├── notebooks/
│ │ └── day12_model_evaluation.ipynb # Jupyter Notebook
│ ├── outputs/
│ │ ├── confusion_matrix.png # Saved confusion matrix
│ │ └── roc_curve.png # Saved ROC curve
│ ├── README.md # Documentation

---

## 📊 Model Evaluation Metrics

We evaluate our Logistic Regression model using the following metrics:

1. **Accuracy** → Ratio of correctly predicted observations to total observations.  
   - `accuracy_score(y_test, y_pred)`

2. **Precision** → Ratio of correctly predicted positive observations to total predicted positives.  
   - `precision_score(y_test, y_pred)`

3. **Recall (Sensitivity)** → Ratio of correctly predicted positives to actual positives.  
   - `recall_score(y_test, y_pred)`

4. **F1-Score** → Weighted average of Precision and Recall.  
   - `f1_score(y_test, y_pred)`

5. **Confusion Matrix** → Table showing TP, TN, FP, FN.  
   - `confusion_matrix(y_test, y_pred)`

6. **ROC Curve & AUC** → Measures how well the model distinguishes between classes.  
   - `roc_curve(y_test, y_prob)`  
   - `roc_auc_score(y_test, y_prob)`

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/Akhtar-Abas/Day12_Model_Evaluation_Metrics.git
cd Day12_Model_Evaluation_Metrics
