# Sampling Techniques on Imbalanced Credit Card Dataset

## Objective
The objective of this assignment is to study the importance of sampling techniques in handling imbalanced datasets and to analyze how different sampling strategies affect the performance of various machine learning models.

---

## Dataset
The dataset used in this assignment represents credit card transactions.
- Class `0` represents normal transactions.
- Class `1` represents fraudulent transactions.

The dataset is highly imbalanced, with fraudulent transactions being significantly fewer than normal ones.

---

## Sampling Techniques Applied
To handle class imbalance, the following sampling techniques were applied:

1. **Random Oversampling** – Increases minority class samples by duplication.
2. **Random Undersampling** – Reduces majority class samples.
3. **SMOTE (Synthetic Minority Oversampling Technique)** – Generates synthetic samples for the minority class.
4. **SMOTE–Tomek** – Combines oversampling with noise removal.
5. **No Sampling** – Baseline case using the original imbalanced dataset.

---

## Machine Learning Models Used
The following machine learning models were trained and evaluated:

- Logistic Regression  
- Decision Tree Classifier  
- Random Forest Classifier  
- Naive Bayes Classifier  
- Support Vector Machine (SVM)

---

## Methodology
1. The dataset was loaded and analyzed to observe class imbalance.
2. Features and target variable were separated.
3. Each sampling technique was applied to balance the dataset.
4. The dataset was split into training and testing sets.
5. All five models were trained on each sampled dataset.
6. Model performance was evaluated using **accuracy**.
7. Results were recorded and compared.

---

## Results

The performance of five machine learning models was evaluated using five different sampling techniques.
The accuracy (%) obtained for each combination is shown below.

| Model ↓ / Sampling → | Random OverSampling | Random UnderSampling | SMOTE | SMOTE–Tomek | No Sampling |
|----------------------|--------------------|----------------------|-------|-------------|-------------|
| Logistic Regression  | 91.70 | 66.67 | 90.39 | 92.17 | 98.28 |
| Decision Tree        | 98.47 | 66.67 | 98.03 | 98.43 | 97.41 |
| Random Forest        | 99.78 | 16.67 | 99.13 | 99.78 | 98.71 |
| Naive Bayes          | 78.17 | 50.00 | 84.50 | 89.26 | 95.69 |
| SVM                  | 68.56 | 16.67 | 67.69 | 66.67 | 98.71 |

From the results, **Random Forest with Random OverSampling and SMOTE–Tomek** achieved the highest accuracy.

![Model Performance under Different Sampling Techniques](result_plot.png)

---

## Conclusion

The experiment shows that sampling techniques play a crucial role in handling imbalanced datasets.
Random OverSampling and SMOTE-based methods significantly improved model performance.
Among all combinations, Random Forest consistently achieved the highest accuracy, making it the most effective model for this dataset.

---

## Tools and Libraries
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  
- Imbalanced-learn  

---

