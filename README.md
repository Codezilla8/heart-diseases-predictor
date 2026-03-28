# Heart Disease Prediction

A machine learning application that predicts heart stroke risk based on medical parameters using the most accurate algorithm after comparing the accuracy.

KNN was selected as the best algorithm after comparing multiple machine learning algorithms to identify the one with the highest accuracy and performance on the heart disease dataset.

## Overview

This project provides a web-based interface to assess heart stroke risk by analyzing key health metrics. The model was trained on heart disease datasets and uses a KNN classifier for predictions.

## Features

- Interactive web interface built with Streamlit
- Real-time predictions based on user input
- Takes into account multiple health factors including:
  - Age and sex
  - Blood pressure and cholesterol levels
  - Chest pain type and ECG results
  - Heart rate and exercise-induced angina
  - ST depression and slope measurements

## Project Files

- `app.py` - Main Streamlit application
- `Heart.ipynb` - Initial analysis and notebook
- `HeartdiseaseFinal.ipynb` - Final model development notebook
- `heart.csv` - Dataset used for training
- `knn_heart_model.pkl` - Trained KNN model
- `heart_scaler.pkl` - Feature scaler for normalization
- `heart_columns.pkl` - Expected feature columns

## Installation

1. Install dependencies:
   ```
   pip install streamlit pandas scikit-learn joblib
   ```

2. Ensure all model files (.pkl) are in the project directory.

## Usage

Run the application:
```
streamlit run app.py
```

Then open your browser and navigate to the provided local URL (typically `http://localhost:8501`).

Enter your health metrics and click "Predict" to get a stroke risk assessment.

## Model

The prediction model uses K-Nearest Neighbors classification with preprocessed health data. Features are scaled for consistent model performance.


## License

NA
