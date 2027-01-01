# Student Performance Prediction | Random Forest & Grid Search

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A scikit-learn notebook exploring whether demographics and test-preparation features can predict a student's math pass/fail outcome.

## Method

The Students Performance in Exams dataset contains 1,000 rows. The target is `math_score >= 50`; subject scores and average scores are excluded from the inputs. The notebook explores score distributions, correlations and preparation groups, then builds a `ColumnTransformer`/one-hot-encoding pipeline with Random Forest and 3-fold GridSearchCV.

## Recorded results

| Metric | Value |
|---|---:|
| Best training cross-validation accuracy | 86.75% |
| Held-out test accuracy | **89.50%** |

The numeric results come from the printed notebook output; an old plot title instead says 88.5%.

## Reproduce the experiment

1. Clone this repository and open [`student-performance-prediction.ipynb`](student-performance-prediction.ipynb) in Jupyter or a hosted notebook environment.
2. Install the dependencies (prefer a fresh virtual environment):

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
3. Attach `StudentsPerformance.csv` from [Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams), or replace the original Kaggle input path.
4. Run the notebook from top to bottom.

## Interpretation and limitations

This is a single, unseeded holdout split. Check class imbalance, fairness across groups, recall and a majority baseline before interpreting the accuracy. This model is not validated for educational decisions or student screening.
