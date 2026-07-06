# Task 5: Decision Trees and Random Forests

## Objective
Build classification models using Decision Tree and Random Forest algorithms to predict heart disease and compare their performance.

## Dataset
- Heart Disease Dataset
- Source: https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Workflow
1. Imported required libraries
2. Loaded the Heart Disease dataset
3. Explored the dataset using head(), info(), describe(), shape()
4. Checked for missing and duplicate values
5. Analyzed the target variable distribution
6. Split the dataset into training and testing sets
7. Trained a Decision Tree Classifier
8. Evaluated the model using Accuracy, Classification Report, and Confusion Matrix
9. Visualized the Decision Tree
10. Trained a Random Forest Classifier
11. Evaluated the Random Forest model
12. Compared both models
13. Visualized Feature Importance

## Results
- Decision Tree Accuracy: 0.9853658536585366%
- Random Forest Accuracy: 98.53658536585366%

> Replace the above values with your actual output.

## Files Included

```
Task-5-Decision-Trees-and-Random-Forests/
│
├── decision_tree_random_forest.ipynb
├── heart.csv
├── README.md
├── requirements.txt
│
└── images/
    ├── decision_tree.png
    ├── feature_importance.png
    └── target_distribution.png
```

## Conclusion

- Decision Tree and Random Forest models were implemented successfully.
- Random Forest generally provides better accuracy because it combines multiple decision trees and reduces overfitting.
- Feature Importance helped identify the most influential features for heart disease prediction.