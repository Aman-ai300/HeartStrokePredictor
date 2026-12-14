
# Heart Stroke Predictor

## Project Overview
A machine learning application that predicts
the likelihood of heart disease using patient
health parameters.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Logistic Regression
- Streamlit
- Google Colab

## Project Structure
- app.py - Streamlit application
- heart_disease_prediction.ipynb - Model training
- lr_heart.pkl - Trained model
- scaler.pkl - Feature scaler
- columns.pkl - Expected input columns
- requirements.txt - Dependencies

## How to Run Locally

1. Install dependencies:

   pip install -r requirements.txt

2. Run the application:

   streamlit run app.py

## Machine Learning Approach

### Algorithms Evaluated
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Support Vector Machine
- Naive Bayes

### Final Model
Logistic Regression

The models were evaluated and compared
to identify a suitable model for the
heart disease prediction task.

### Model Evaluation
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## Disclaimer
This application is an educational
machine learning demonstration and is
not a substitute for medical diagnosis.
