# Task 6 - Binary Classification

## Objective
Build a binary classification model and evaluate its performance using multiple metrics beyond accuracy.

## Dataset
Breast Cancer Wisconsin Dataset (scikit-learn)

## Tools Used
- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Steps Performed
- Loaded and explored the dataset.
- Split the data into training, validation, and test sets.
- Trained a Logistic Regression classifier.
- Generated a confusion matrix.
- Evaluated Accuracy, Precision, Recall, and F1-score.
- Plotted ROC and Precision-Recall curves.
- Compared multiple decision thresholds.
- Selected the best threshold based on business cost.
- Checked the class distribution for imbalance.

## Results
- Accuracy: 98.25%
- Precision: 97.30%
- Recall: 100.00%
- F1-Score: 98.63%
- ROC AUC: 1.00
- Average Precision: 1.00
- Selected Threshold: 0.6

## Conclusion
The Logistic Regression model achieved excellent performance on the validation data. A threshold of 0.6 was selected as it provided perfect precision, recall, and F1-score on the validation set. The slight class imbalance was considered during evaluation.