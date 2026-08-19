# Explainable AI-Based Heart Failure Prediction System

## Project Overview

This project uses Machine Learning and Explainable Artificial Intelligence (XAI) to predict the risk of heart failure using clinical patient data.

Multiple machine learning algorithms were trained and compared to identify the best-performing model. SHAP (SHapley Additive exPlanations) was used to explain the predictions and identify the most important clinical features influencing the model.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib
- Seaborn
- Google Colab

## Machine Learning Models

The following models were trained and compared:

1. Logistic Regression
2. Random Forest Classifier
3. XGBoost Classifier

Model performance was evaluated using accuracy scores.

## Explainable AI

SHAP was used to make the machine learning model more interpretable.

The project includes:

- Feature importance analysis
- SHAP summary plot
- SHAP bar plot
- Individual patient prediction explanation
- SHAP waterfall plot

These visualizations help explain how different clinical features influence heart failure predictions.

## Dataset

The project uses the Heart Failure Clinical Records dataset.

Clinical features include:

- Age
- Anaemia
- Creatinine Phosphokinase
- Diabetes
- Ejection Fraction
- High Blood Pressure
- Platelets
- Serum Creatinine
- Serum Sodium
- Sex
- Smoking
- Follow-up Time

### Target Variable

`DEATH_EVENT`

- `0` = Patient survived
- `1` = Patient died during the follow-up period

## Project Workflow

1. Load the dataset
2. Explore and prepare the data
3. Separate features and target variable
4. Split the data into training and testing sets
5. Train multiple machine learning models
6. Compare model accuracy
7. Evaluate predictions using a confusion matrix
8. Select the final model
9. Apply SHAP Explainable AI
10. Explain individual patient predictions
11. Save the trained model

## Results

The machine learning models were compared based on prediction accuracy.

The final model was analyzed using SHAP to provide transparent and interpretable predictions.

## How to Run

Open the Jupyter Notebook:

`Untitled3.ipynb`

Run all cells in order using Google Colab or Jupyter Notebook.

## Future Improvements

- Improve model performance using hyperparameter tuning
- Add cross-validation
- Build a web application using Streamlit
- Deploy the model online
- Add more clinical datasets
- Improve prediction interpretability

## Author

Udayasri Madadi

## Disclaimer

This project is for educational and research purposes only. It is not intended to replace professional medical advice, diagnosis, or treatment.