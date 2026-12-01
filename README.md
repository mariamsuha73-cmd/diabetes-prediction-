# diabetes-prediction-
Diabetic prediction using logistic regression on the Pima Indians datasets.
A machine learning project that predicts whether a patient has diabetes from medical measurements, using **Logistic Regression** on the Pima Indians Diabetes dataset.

> **Note:** This is a learning project. It is not a medical tool and must not be used for real diagnosis.

## About the Project
The model takes 8 health measurements as input and predicts whether the patient is diabetic (1) or not diabetic (0).

**Input features:**
Pregnancies, Glucose, Blood Pressure, Skin Thickness, Insulin, BMI, Diabetes Pedigree Function, Age

## Workflow
1. Load the dataset with pandas
2. Split into features (X) and target (Outcome)
3. Train/test split (80% / 20%)
4. Scale features with StandardScaler
5. Train a Logistic Regression model
6. Evaluate with accuracy, a confusion matrix, and a classification report
7. Predict on a new sample patient

## Tools Used
Python, NumPy,vscode, pandas, scikit-learn, matplotlib, seaborn

## How to Run

1. Clone this repository or download the files
2. Install the libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

3. Keep `diabetes.csv` in the same folder as the script
4. Run:

```bash
python diabetes_prediction.py
```

## Results

- **Accuracy:** XX.XX% *(replace with your number)*

![Confusion Matrix](confusion_matrix.png)

## Dataset

Pima Indians Diabetes Database, originally from the National Institute of Diabetes and Digestive and Kidney Diseases. It is available on Kaggle and the UCI Machine Learning Repository.

## Future Improvements

- Replace zero values in Glucose, Blood Pressure, Skin Thickness, Insulin, and BMI (they represent missing data)
- Compare with other models such as Random Forest
- Report precision and recall for the diabetic class
- Build a simple web app for predictions

## Author

Fathima Suha
