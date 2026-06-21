# Project 2: Diabetes Prediction

Algorithm: Logistic Regression
Dataset: diabetes.csv (included, 80 rows: glucose, bmi, age, blood_pressure, outcome)
Outcome: 1 = Diabetic, 0 = Not Diabetic

## Files
- diabetes_prediction.py — main script
- diabetes.csv — dataset

## Setup in VS Code

1. Put both files in one folder, open the folder in VS Code.
2. Open a terminal in VS Code.
3. Install required libraries (skip if already installed):
   pip install pandas scikit-learn matplotlib
4. Run the script:
   python diabetes_prediction.py

## What the script does
1. Loads the dataset.
2. Selects glucose, bmi, age, blood_pressure as inputs and outcome as the target.
3. Splits data into training (80%) and testing (20%) sets.
4. Trains a Logistic Regression model.
5. Evaluates it using Accuracy and a Confusion Matrix.
6. Predicts diabetes status for 3 sample patients using a reusable function.
7. Shows the confusion matrix as a heatmap.

## Predict a new patient
Call the function with 4 numbers, anywhere in the script:
predict_diabetes(glucose, bmi, age, blood_pressure)

Example:
predict_diabetes(150, 32.0, 40, 88)

## Next step
Once this runs successfully, tell me and I will give you Project 3: Cancer Detection.
