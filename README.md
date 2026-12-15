# California Housing – Regression Analysis

## Project Overview

This project focuses on implementing and evaluating different regression algorithms in supervised machine learning using the California Housing dataset available in the Scikit-learn library.

The primary objective is to predict median house values based on various housing characteristics and compare the performance of five regression models.

## Project Objectives

- Load and explore the California Housing dataset.
- Perform data preprocessing and feature scaling.
- Implement five regression algorithms.
- Evaluate and compare model performance.
- Visualize model performance.
- Identify the best and worst-performing regression algorithms.

## Dataset Description

The California Housing dataset consists of 20,640 records and 9 columns, including 8 independent variables and 1 target variable.

| Feature | Description |
|---|---|
| MedInc | Median income |
| HouseAge | Median house age |
| AveRooms | Average number of rooms |
| AveBedrms | Average number of bedrooms |
| Population | Population |
| AveOccup | Average household occupancy |
| Latitude | Geographical latitude |
| Longitude | Geographical longitude |
| MedHouseVal | Median house value (target variable) |

**Dataset Source:** Scikit-learn – `fetch_california_housing()`

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Project Methodology

### 1. Data Loading and Preprocessing

- Loaded the California Housing dataset.
- Converted the dataset into a Pandas DataFrame.
- Performed exploratory data analysis.
- Checked for missing values and duplicate records.
- Separated independent and dependent variables.
- Split the dataset into 80% training and 20% testing data.
- Used StandardScaler for feature standardization.
- Prevented data leakage by fitting the scaler only on training data.
- Used `random_state=42` to ensure reproducibility.

### 2. Regression Algorithms Implemented

| Algorithm | Description |
|---|---|
| Linear Regression | Establishes a linear relationship between features and the target variable. |
| Decision Tree Regressor | Uses decision rules to capture nonlinear relationships. |
| Random Forest Regressor | Combines 100 decision trees to improve prediction accuracy. |
| Gradient Boosting Regressor | Builds trees sequentially to reduce prediction errors. |
| Support Vector Regression (SVR) | Uses an RBF kernel to capture nonlinear relationships. |

### 3. Model Evaluation

The performance of each regression algorithm is evaluated using the following metrics:

- **Mean Squared Error (MSE):** Measures the average squared difference between actual and predicted values.
- **Mean Absolute Error (MAE):** Measures the average absolute prediction error.
- **R² Score:** Measures the proportion of target variance explained by the model.

Lower MSE and MAE values and higher R² scores indicate better model performance.

### 4. Data Visualization

A horizontal bar chart is used to compare the R² scores of all five regression models and identify their relative performance.

## Key Findings

- The dataset contains no missing values or duplicate records.
- Feature standardization is applied to Linear Regression and Support Vector Regression.
- Tree-based models are trained using unscaled features.
- Ensemble models can capture complex nonlinear relationships between housing characteristics and median house values.
- Models are ranked based on their R² scores to identify the best and worst-performing algorithms.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries using `pip install pandas numpy matplotlib seaborn scikit-learn`.
3. Open the Jupyter Notebook in Jupyter Notebook or Google Colab.
4. Run all cells sequentially to generate the analysis, predictions, evaluation metrics and visualization.

## Conclusion

This project demonstrates the practical application of supervised machine learning regression techniques for predicting median house values.

By implementing and comparing five regression algorithms, the project highlights the importance of data preprocessing, feature scaling, model selection and performance evaluation in developing reliable machine learning models.

## Author

**Neethu Joseph**
