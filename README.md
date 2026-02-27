# **Student-Success-Predictor**
## Dataset Description
The model uses the Student_Performance.csv dataset, which includes:

Hours Studied: Total time dedicated to studies.

Previous Scores: Scores achieved in previous exams.

Extracurricular Activities: Involvement in non-academic activities (Binary: Yes/No).

Sleep Hours: Average daily sleep duration.

Sample Question Papers: Number of practice papers completed.

Performance Index: The target variable representing overall success.

## Implementation Steps
Data Cleaning: Handled categorical variables by mapping "Extracurricular Activities" to numerical values (1 for Yes, 0 for No).

Correlation Analysis: Used a heatmap to visualize how each feature correlates with the Performance Index.

Model Training: Split the data into 80% training and 20% testing sets using train_test_split.

Regression: Trained a LinearRegression model to calculate feature coefficients and make predictions.

## Model Results
The model demonstrated high predictive accuracy:

Mean Squared Error (MSE): 4.18

R-Squared (R2) Score: 0.9887 (Explains 98.87% of the variance).

Feature Impact
Based on the model coefficients, Hours Studied had the highest positive impact on the performance index, followed by Previous Scores.

## Installation & Usage
Clone this repository to your local machine.

Ensure you have the following Python libraries installed:

Bash
pip install pandas numpy matplotlib seaborn scikit-learn
Open Student_Success_Predictor.ipynb in Jupyter Notebook or VS Code.

Run all cells to see the data analysis and model performance.
