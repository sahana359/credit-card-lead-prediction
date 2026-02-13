# Credit Card Lead Prediction

This project aims to predict whether a customer is likely to show interest in a credit card offer based on various features such as demographic, behavioral, and financial data. The dataset is analyzed, preprocessed, and used to train multiple machine learning models to achieve the best prediction performance.

## Table of Contents
- [Dataset](#dataset)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Data Preprocessing](#data-preprocessing)
- [Modeling](#modeling)
- [Performance Improvement](#performance-improvement)
- [Technologies Used](#technologies-used)
- [How to Run](#how-to-run)

## Dataset
The dataset consists of two files:
- `train.csv`: Contains the training data with features and the target variable `Is_Lead`.
- `test.csv`: Contains the test data with features only.

### Key Features:
- `Age`: Age of the customer.
- `Vintage`: Number of months the customer has been associated with the bank.
- `Avg_Account_Balance`: Average account balance of the customer.
- `Credit_Product`: Whether the customer has a credit product.
- `Region_Code`, `Occupation`, `Channel_Code`: Categorical features representing customer demographics and behavior.
- `Is_Lead`: Target variable indicating interest in the credit card (1 for interested, 0 for not interested).

## Exploratory Data Analysis (EDA)
EDA was performed to understand the dataset and uncover insights:
- Distribution of numerical features like `Age`, `Vintage`, and `Avg_Account_Balance`.
- Analysis of class imbalance in the target variable `Is_Lead`.
- Visualization of relationships between features and the target variable using plots such as box plots, histograms, and pie charts.

## Data Preprocessing
The following preprocessing steps were applied:
1. Handling missing values:
   - Missing values in `Credit_Product` were replaced with "Unknown".
2. Encoding categorical variables:
   - Label encoding was used for categorical features.
3. Scaling numerical features:
   - StandardScaler was applied to normalize numerical columns.
4. Log transformation:
   - Applied to `Avg_Account_Balance` to reduce skewness.
5. Splitting data:
   - The dataset was split into training and testing sets.

## Modeling
Three machine learning models were trained and evaluated:
1. **Decision Tree Classifier**
2. **Random Forest Classifier**
3. **XGBoost Classifier**

### Metrics Used:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

## Performance Improvement
To address class imbalance, the SMOTE (Synthetic Minority Oversampling Technique) was applied to the training data. Models were retrained on the balanced dataset, and their performance was reevaluated.

## Technologies Used
- **Python**: Programming language.
- **Libraries**:
  - `pandas`, `numpy`: Data manipulation and analysis.
  - `matplotlib`, `seaborn`: Data visualization.
  - `scikit-learn`: Machine learning models and preprocessing.
  - `xgboost`: Gradient boosting model.
  - `imblearn`: SMOTE for handling class imbalance.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/sahana359/credit-card-lead-prediction.git
   ```
2. Navigate to the project directory:
   ```bash
   cd credit-card-lead-prediction
   ```
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open the Jupyter Notebook `credit-card-lead-prediction.ipynb` and run the cells sequentially.

## Conclusion
This project demonstrates the use of machine learning techniques to predict customer interest in credit card offers. By addressing class imbalance and leveraging multiple models, the project aims to achieve robust and accurate predictions.
