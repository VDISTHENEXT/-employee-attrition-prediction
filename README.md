# Employee Attrition Prediction

A machine learning project developed using Orange Data Mining and Python to predict the probability of employee attrition through classification and ensemble learning.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Orange](https://img.shields.io/badge/Orange-Data%20Mining-orange)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-blue)
![ROC-AUC](https://img.shields.io/badge/ROC--AUC-0.83554-brightgreen)
![Version](https://img.shields.io/badge/Version-1.0-purple)

## Project Overview

This project was developed for the Kaggle Playground Series Season 6, Episode 12 competition: Predicting Employee Attrition.

The objective is to predict the probability of an employee leaving an organization using structured employee data and machine learning algorithms.

## Results

| Metric | Result |
|---|---:|
| Public ROC-AUC | 0.83554 |
| Initial Leaderboard Rank | 1777 |
| Training Records | 699,689 |
| Test Records | 299,867 |
| Models Evaluated | 4 |
| Models Ensembled | 3 |
| Submission Attempt | 1 |

The leaderboard rank represents the position at the time of the first submission and may change throughout the competition.

## Technologies Used

- Orange Data Mining
- Python
- NumPy
- Pandas
- Scikit-learn
- Git and GitHub
- Kaggle

## Dataset

The competition provides three files:

- train.csv: Labeled employee records used for training.
- test.csv: Unlabeled employee records used for prediction.
- sample_submission.csv: Required submission format.

The target variable is `attrition`, representing whether an employee leaves the organization.

Competition datasets are not included in this repository.

## Machine Learning Workflow

```mermaid
flowchart TD
    A[Training Dataset] --> B[Exploratory Data Analysis]
    B --> C[Feature Ranking]
    C --> D[Model Evaluation]
    D --> E[Logistic Regression]
    D --> F[Random Forest]
    D --> G[Gradient Boosting]
    D --> H[Tuned Gradient Boosting]
    E --> I[Python Script]
    G --> I
    H --> I
    J[Test Dataset] --> I
    I --> K[Probability Ensemble]
    K --> L[Submission CSV]
    L --> M[Kaggle Evaluation]
```

## Model Evaluation

The initial models were evaluated using stratified 3-fold cross-validation on a sample of 34,985 training records.

| Model | ROC-AUC | Accuracy | F1 Score |
|---|---:|---:|---:|
| Logistic Regression | 0.832 | 0.845 | 0.410 |
| Gradient Boosting | 0.832 | 0.844 | 0.423 |
| Tuned Gradient Boosting | 0.832 | 0.843 | 0.425 |
| Random Forest | 0.783 | 0.833 | 0.368 |

Precision, recall and F1 were evaluated for the positive attrition class.

ROC-AUC was selected as the primary evaluation metric because it is the official competition scoring metric.

## Ensemble Learning

The final submission combines probability predictions from three models:

- Logistic Regression
- Gradient Boosting
- Tuned Gradient Boosting

Each model contributes equally to the final prediction.

Final Probability = (LR + GB + Tuned GB) / 3

Random Forest was evaluated but excluded from the final ensemble due to its lower validation ROC-AUC.

## Python Integration

Orange's Python Script widget is used to:

1. Receive the training and testing datasets.
2. Receive the machine learning learners.
3. Train models on the complete training dataset.
4. Generate positive-class probabilities.
5. Combine predictions through probability averaging.
6. Export the Kaggle submission CSV.

## Repository Structure

```text
employee-attrition-prediction/
├── employee_attrition.ows
├── README.md
└── .gitignore
```

The Orange workflow contains the widget configuration and integrated Python script.

## How to Run

1. Install Orange Data Mining.
2. Download the datasets from the Kaggle competition.
3. Open employee_attrition.ows in Orange.
4. Reconnect the training and testing CSV files.
5. Ensure attrition is the training target and id is excluded from model features but retained for submission.
6. Open the Python Script widget.
7. Run the script.
8. Locate the generated submission.csv on the Desktop.

Training time depends on the available hardware.

## Limitations

- The initial cross-validation used a subset of the training data.
- Logistic Regression produced a convergence warning during full-data training.
- The public leaderboard evaluates only a portion of the test dataset.
- The final private leaderboard score may differ.
- The workflow must be connected to the original datasets before execution.

## Future Improvements

- Experiment with CatBoost, XGBoost and LightGBM.
- Improve feature engineering.
- Optimize model hyperparameters.
- Tune ensemble weights using validation predictions.
- Improve Logistic Regression convergence.
- Evaluate using larger validation samples.
- Target a ROC-AUC score above 0.84000.

## Version History

### Version 1.0

- Exploratory data analysis using Orange.
- Evaluation of four classification models.
- Integration of Orange with Python.
- Probability-based ensemble of three models.
- Successful Kaggle submission.
- Public ROC-AUC of 0.83554.

## Competition

[Kaggle - Predicting Employee Attrition](https://www.kaggle.com/competitions/playground-series-s6e12)

## Author

Vidyanshi Rajwadha

GitHub: [VDISTHENEXT](https://github.com/VDISTHENEXT)

## Project Status

Version 1.0 completed. Further model experimentation and optimization are planned.

