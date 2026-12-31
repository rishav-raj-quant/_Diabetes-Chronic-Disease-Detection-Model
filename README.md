# Diabetes Classification: Machine Learning Exercise

This repository contains Python code for experimenting with binary classification on a diabetes dataset. It is an educational modelling exercise, not a clinically validated screening or diagnostic tool.

## Models currently implemented

The training module includes:

- Support Vector Classifier with a GridSearchCV parameter search.
- Random Forest.
- Gradient Boosting.
- AdaBoost.
- Logistic Regression with a GridSearchCV search over regularization strength.

The data workflow reads a CSV file, separates the final column as the target, creates a stratified train/test split, and scales the features using a `StandardScaler` fitted on the training data.

## Files

- `diabetes_model_trainer.py` — data loading, preprocessing, model training, comparison and model saving.
- `diabetes_predictor.py` — loads a saved model and provides single-record and batch prediction helpers.
- `demo_diabetes_prediction.ipynb` — notebook demonstration.
- `COMPONENTS.md` and `DEPLOYMENT_GUIDE.md` — supporting project notes.
- `requirements.txt` — Python dependencies.

## Data and running

A compatible diabetes dataset is required. The repository does not currently include a dataset file. Pass the local CSV path to `DiabetesModelTrainer.load_and_preprocess_data()`, then use the training and evaluation methods in the module.

The README previously listed XGBoost and MLP models and fixed performance figures. Those are not supported by the current trainer implementation, so they are not presented as implemented results here. Run the code on a documented dataset and record the split, class balance, metrics and random seed before adding performance numbers.

## Limitations

- The current predictor's confidence value is the maximum class probability; it should not be interpreted as a calibrated probability of diabetes.
- The risk labels and lifestyle suggestions are illustrative code, not clinical recommendations.
- No external clinical validation, regulatory review or real-world deployment is claimed.

Do not use this project to diagnose, screen or make treatment decisions. Clinical use would require qualified medical oversight, appropriate datasets, calibration, bias assessment and independent validation.
