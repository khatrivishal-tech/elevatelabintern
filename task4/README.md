# Task 4: Classification with Logistic Regression

## Objective
Build a binary classification model using Logistic Regression to predict whether a tumour is Benign or Malignant.

## Dataset
- **Dataset:** Breast Cancer Wisconsin Dataset
- **Total Records:** 569
- **Input Features:** 30
- **Target Column:** diagnosis
- **Benign (0):** 357
- **Malignant (1):** 212

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Steps Performed
1. Loaded and explored the dataset.
2. Removed unnecessary columns and handled missing values.
3. Converted diagnosis labels into binary values.
4. Separated features and target.
5. Split data into training and testing sets (80:20).
6. Standardized the features using StandardScaler.
7. Trained a Logistic Regression model.
8. Evaluated the model using Accuracy, Precision, Recall and ROC-AUC.
9. Visualized the Confusion Matrix and ROC Curve.
10. Tuned the classification threshold from 0.5 to 0.3.

## Model Performance

| Metric | Threshold 0.5 |
|---|---:|
| Accuracy | 96.49% |
| Precision | 97.50% |
| Recall | 92.86% |
| ROC-AUC | 99.60% |

### Threshold Tuning

At a threshold of 0.3:
- Precision: 97.62%
- Recall: 97.62%
- False Negatives: Reduced from 3 to 1.

## Conclusion
Successfully implemented a binary classification model using Logistic Regression. Learned about the sigmoid function, classification metrics, confusion matrix, ROC curve and threshold tuning.

## Project Structure
```text
task4/
├── dataset/
│   └── data.csv
├── images/
├── srctask4.ipynb
└── README.md
```
