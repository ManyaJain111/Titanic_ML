## Solution for Titanic Passenger survival prediction Kaggle contest

[Kaggle Notebook Link](https://www.kaggle.com/code/manyajain3133/titanic-tutorial?scriptVersionId=305770397)


# Titanic Survival Prediction

This project analyzes the Titanic dataset from Kaggle to predict passenger survival using machine learning models. It demonstrates data preprocessing, feature engineering, model training, and evaluation using Python libraries like pandas, numpy, scikit-learn, and matplotlib.

## Features & Preprocessing

- Handle missing values: Age, Fare, Embarked, Cabin
- Feature creation:
  - Deck (from Cabin)
  - Title (from Name)
  - FamilySize and FamilyGroup
  - Child and WomanOrChild indicators
- Binning: Age and Fare discretization
- One-hot encoding for categorical variables

## Models Used

- Random Forest Classifier (baseline and tuned)
- Gradient Boosting Classifier
- Bagging with Decision Trees
- AdaBoost Classifier
- Logistic Regression

**Evaluation metrics:** Accuracy and ROC-AUC

| Model               | Accuracy | ROC-AUC |
|--------------------|---------|---------|
| Random Forest       | 0.8325  | 0.9012  |
| Tuned Random Forest | 0.8381  | 0.9063  |
| Gradient Boosting   | 0.8337  | 0.9051  |
| Bagging (DecisionTree) | 0.8256 | 0.8954 |
| AdaBoost            | 0.8224  | 0.8930  |
| Logistic Regression | 0.7945  | 0.8767  |

## Visualizations

- Survival rate by gender
- Survival rate by cabin availability
- Distribution of survival across decks and family groups