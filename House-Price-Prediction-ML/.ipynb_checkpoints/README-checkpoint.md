# 🏠 House Price Prediction

A Machine Learning project that predicts house prices based on various features such as area, number of bedrooms, location, and other property attributes. This project demonstrates a complete end-to-end ML workflow including data preprocessing, feature engineering, model training, and evaluation.

---

## 📌 Project Overview

Predict residential property sale prices using machine learning techniques and housing-related features. It helps understand how different factors influence property prices and applies machine learning techniques to real-world housing data.

---

## 🎯 Objectives

- Clean and preprocess housing data.
- Train and compare regression models.
- Evaluate model performance.
- Predict house sale prices.

---

## 📊 Dataset

- Source: Kaggle
- Training Records: 1460 houses
- Test Records: 1459 houses
- Features: 80 explanatory variables including:
    - Area
    - Number of Rooms
    - Garage Capacity
    - Neighborhood
    - Exterior Type
    - Basement Quality
    - Other property-related attributes
- Additional files included:
    - data_description.txt: Detailed explanation of all dataset features.
    - sample_submission.csv: Example Kaggle submission format.

---

## ⚠️ Important Note: Missing Values

For several categorical features, missing values represented the absence of a property characteristic rather than missing information. In such cases, missing values were replaced with "None" to preserve the meaning of the data.

---

## 🔄 Data Preprocessing

- Checked for missing values (found and handled)
- Applied one-hot encoding to categorical variables
- Split train data into training and testing sets

---

## 🤖 Models Used

Model| Description
Linear Regression| Assumes linear relationship between features and target
Decision Tree| Captures non-linear patterns using tree-based splits
Random Forest| Ensemble model that capture complex relationships between features and improves performance

---

## 📈 Model Performance

Model| R² Score
Linear Regression| ~0.44
Random Forest| ~0.79
Decision Tree| ~0.89

---

## 🔍 Interpretation

- Linear Regression achieved the lowest performance, suggesting that simple linear relationships alone were insufficient to accurately model house prices.
- Decision Tree improved performance by capturing non-linear relationships and interactions between housing features.
- Random Forest achieved the highest performance by combining multiple decision trees, resulting in stronger predictive accuracy and better generalization.

Overall, the results suggest that house prices are influenced by complex relationships that are more effectively captured by ensemble tree-based models.

---
## Model Comparison

![Model Comparison](images/model_comparison.png)

Comparison of R² scores across all evaluated models.

## Overfitting Analysis

![Overfitting Analysis](images/overfitting_analysis.png)

Comparison of training and testing performance to assess model generalization.

## Actual vs Predicted

![Actual vs Predicted](images/actual_vs_predicted.png)

Relationship between actual and predicted house prices.

## Feature Importance

![Feature Importance](images/feature_importance.png)

Most influential features used by the Random Forest model.

## 🚀 Future Improvements

- Try advanced ensemble models
- Perform feature engineering
- Outlier analysis
- Additional model evaluation techniques

## ⚙️ Technologies Used

- Python 🐍
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📌 Conclusion

Random Forest achieved the best performance with an R² score of approximately 0.891. Cross-validation and error analysis confirmed good generalization, while hyperparameter tuning showed that the default model was already well-optimized. The project demonstrates a complete machine learning workflow from data preprocessing to model evaluation and prediction.