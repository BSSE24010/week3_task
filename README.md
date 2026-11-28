# Week 3 – Supervised Models on Loan Prediction

**Dataset:** Loan Prediction (Kaggle) – 614 rows, 13 columns, target `Loan_Status` (Y = approved, N = rejected). File: `loan_prediction.csv`.

## Summary
- Cleaned the data (missing values, text encoding), checked class balance (69% approved / 31% rejected) and made a stratified 80/20 split with StandardScaler fitted on train only.
- Trained KNN (best K = 7), Decision Tree (best max_depth = 2) and Logistic Regression, and compared them using accuracy, confusion matrix, precision, recall and F1.
- Accuracy alone is misleading here because the classes are unbalanced, so F1 of the rejected class and macro-F1 were also checked.

## Best model
**Logistic Regression** – Accuracy **86.2%**, F1 (approved) 0.908.

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| KNN (K=7) | 0.8455 | 0.8300 | 0.9765 | 0.8973 |
| Decision Tree (depth=2) | 0.8537 | 0.8317 | 0.9882 | 0.9032 |
| Logistic Regression | 0.8618 | 0.8400 | 0.9882 | 0.9081 |

## How to run
```bash
git clone https://github.com/<BSSE24010>/week3-supervised-models.git
cd week3-supervised-models
pip install -r requirements.txt
jupyter notebook week3_supervised_models.ipynb
```
Then use **Kernel > Restart & Run All**. Keep `loan_prediction.csv` in the same folder as the notebook.
