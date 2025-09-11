# Loan Eligibility Prediction System

This project is about a machine learning model and a FastAPI application to predict whether a loan application will be approved or not. The project demonstrates a complete machine learning workflow, from data preprocessing and model training to deployment as a RESTful API.

## Project Overview

The core of this project is a machine learning model - a Random Forest Classifier -trained on historical loan data to predict the `Loan_Status` of new applications.

The solution is divided into two main parts:

### Model Training
The `Prediction.ipynb` Jupyter notebook details the entire process of building the predictive model, including:

- **Data Cleaning and Preprocessing**: Handling missing values, encoding categorical features, and scaling numerical data.
- **Model Evaluation**: Comparing multiple classification algorithms (Logistic Regression, SVC, and Random Forest to find the best-performing model.
- **Hyperparameter Tuning**: Optimizing the final model for better performance.
- **Model Persistence**: Saving the trained model and the `StandardScaler` to disk using `joblib` for future use.

### API Deployment
The `app.py` script uses the FastAPI framework to expose the trained model as a REST API. This allows for real-time predictions on new loan applications. The API:

- Loads the pre-trained model and scaler.
- Accepts loan application data via a POST request.
- Preprocesses the input data using the same scaler used during training.
- Returns a prediction of "Approved" or "Not Approved".

## Tools

- **Python**: The main programming language for the project.
- **Pandas & Scikit-learn**: Used for data manipulation, preprocessing, and machine learning.
- **Jupyter Notebook**: For interactive data analysis and model development.
- **FastAPI**: A modern, fast web framework for building the prediction API.
- **Joblib**: For serializing and loading the machine learning model and scaler.
- **Uvicorn**: An ASGI server to run the FastAPI application.

