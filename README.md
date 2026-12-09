# Breast Cancer Classification – Features and Tuning

## UpStartInterns – Task 03

### Project Overview

This project focuses on improving a machine learning model for breast cancer classification using feature engineering, cross-validation and hyperparameter tuning.

### Dataset

Breast Cancer Wisconsin (Original) Dataset from the UCI Machine Learning Repository.

Target classes:

- 0 – Benign
- 1 – Malignant

### Objectives

- Create two engineered features.
- Apply stratified 5-fold cross-validation.
- Optimize model hyperparameters using GridSearchCV.
- Compare model performance before and after optimization.

### Feature Engineering

Two new features were created:

1. Cell Uniformity Average
2. Cell Abnormality Score

### Algorithm Used

Random Forest Classifier

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

### Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### How to Run

1. Clone or download this repository.
2. Install the required libraries using `pip install -r requirements.txt`.
3. Open `Task_03_Features_and_Tuning.ipynb` in Jupyter Notebook.
4. Ensure the dataset is in the same folder as the notebook.
5. Run all cells in sequence.

### Results

The notebook contains cross-validation scores, before-and-after comparison tables, hyperparameter search results and final test evaluation.

### Conclusion

This project demonstrates how feature engineering and hyperparameter optimization can be evaluated systematically to measure their effect on machine learning performance.

This project is intended for educational purposes and is not a clinical diagnostic tool.

### Author

Siddhi Sunil Beloshe

Data Science and Machine Learning Intern – UpStartInterns
