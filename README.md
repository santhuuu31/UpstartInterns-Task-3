# Task 03: Pipelines and Cross-Validation

## Project Overview
This project demonstrates a leak-free Machine Learning pipeline using preprocessing techniques and K-Fold Cross-Validation.

The project combines numerical scaling, categorical encoding, and Logistic Regression into a single pipeline to ensure proper model evaluation.

## Objectives
- Perform numerical feature scaling using StandardScaler.
- Encode categorical features using OneHotEncoder.
- Combine preprocessing and model using Pipeline.
- Apply 5-Fold Stratified Cross-Validation.
- Prevent data leakage.
- Evaluate model performance on unseen test data.

## Technologies Used
- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Details
A synthetic binary classification dataset was generated using Scikit-learn.

- Total Records: 5,000
- Numerical Features: 10
- Categorical Features: 2
- Target Classes: 2
- Training Data: 80%
- Testing Data: 20%

## Machine Learning Algorithm
Logistic Regression

## Preprocessing Techniques
1. StandardScaler – Standardizes numerical features.
2. OneHotEncoder – Converts categorical features into numerical values.
3. ColumnTransformer – Combines numerical and categorical preprocessing.
4. Pipeline – Combines preprocessing and model training.

## Cross-Validation
Used 5-Fold Stratified Cross-Validation to evaluate model performance.

### Average Cross-Validation Results

| Metric | Score |
|---|---:|
| Accuracy | 0.9093 |
| Precision | 0.6751 |
| Recall | 0.2543 |
| F1 Score | 0.3655 |

## Data Leakage Prevention
Data leakage was prevented by:
- Splitting the dataset before training.
- Keeping scaling and encoding inside the pipeline.
- Performing cross-validation only on training data.
- Fitting preprocessing separately within each training fold.
- Keeping the test dataset separate until final evaluation.

## Project Structure

```text
Task-3-Pipelines-Cross-Validation/
│
├── pipelines_cross_validation.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/KasiRayapudi/Task-3-Pipelines-Cross-Validation.git
```

2. Navigate to the project folder:

```bash
cd Task-3-Pipelines-Cross-Validation
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `pipelines_cross_validation.ipynb` and run all cells.

## Conclusion
Successfully implemented a leak-free Machine Learning pipeline using Scikit-learn. The model was evaluated using 5-Fold Stratified Cross-Validation, and final performance was measured on unseen test data.