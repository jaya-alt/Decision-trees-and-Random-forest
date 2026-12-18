# Decision Trees and Random Forests

## Objective
To understand and implement tree-based machine learning algorithms for classification using Decision Trees and Random Forests.

## Dataset
**Heart Disease Dataset**

- Total Records: 303
- Input Features: 13
- Target Variable: Heart Disease
- 0 – No Heart Disease
- 1 – Heart Disease

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Tasks Performed

1. Loaded and explored the Heart Disease dataset.
2. Handled missing values using median imputation.
3. Converted the target variable into binary classification.
4. Split the dataset into training and testing sets.
5. Built a Decision Tree Classifier.
6. Visualized the Decision Tree.
7. Analyzed overfitting and controlled tree depth using `max_depth`.
8. Built a Random Forest Classifier.
9. Compared Decision Tree and Random Forest performance.
10. Analyzed feature importance.
11. Evaluated both models using 5-fold cross-validation.

## Model Performance

| Model | Training Accuracy | Testing Accuracy | CV Accuracy |
|---|---:|---:|---:|
| Decision Tree (Depth=3) | 84.30% | 86.89% | 81.84% |
| Random Forest | 100% | 88.52% | 82.15% |

## Key Observations

- The unrestricted Decision Tree showed overfitting with 100% training accuracy and 73.77% testing accuracy.
- Limiting tree depth to 3 improved testing accuracy to 86.89%.
- Random Forest achieved 88.52% testing accuracy.
- Feature importance helped identify influential features in the prediction process.
- Random Forest achieved slightly better cross-validation accuracy than Decision Tree.

## Conclusion

Both Decision Tree and Random Forest algorithms were successfully implemented for heart disease classification. Random Forest achieved better testing and cross-validation accuracy than the controlled Decision Tree. This task helped understand tree-based learning, ensemble methods, overfitting, feature importance, and cross-validation.# Decision-trees-and-Random-forest
