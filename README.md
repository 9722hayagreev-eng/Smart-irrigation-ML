# Smart Irrigation Prediction Using Machine Learning

## About the Project

This project focuses on predicting irrigation requirements using machine learning classification algorithms.

The objective is to use agricultural data to predict whether irrigation is required, helping support smarter and more efficient water management.

## Project Workflow

The project follows a complete machine learning workflow:

1. **Data Loading** – Importing and understanding the dataset.
2. **Data Cleaning** – Checking missing values, duplicates and handling data quality issues.
3. **Exploratory Data Analysis (EDA)** – Analysing feature distributions, relationships and patterns using visualisations.
4. **Data Preprocessing** – Preparing features and target variables for model training.
5. **Train-Test Split** – Splitting the dataset into training and testing sets.
6. **Model Training** – Implementing and training classification algorithms.
7. **Model Evaluation** – Evaluating model performance using classification metrics.

## Machine Learning Algorithms

The following classification algorithms are implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

## Model Evaluation

The models are evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

## Technologies and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Repository Structure

```text
Smart-Irrigation-ML/
│
├── Smart_Irrigation.ipynb
└── README.md
## Model Performance

The implemented classification models were evaluated using test data.

| Model | Accuracy |
|---|---:|
| K-Nearest Neighbors (KNN) | 94.80% |
| Logistic Regression | 100% |
| Decision Tree | 100% |
| Random Forest | 100% |

### Confusion Matrix

All three models achieved the following confusion matrix:

| | Predicted Negative | Predicted Positive |
|---|---:|---:|
| Actual Negative | 470 | 0 |
| Actual Positive | 0 | 702 |

### Feature Importance

Random Forest feature importance:

| Feature | Importance |
|---|---:|
| Soil Moisture Resistance (Ohm) | 98.84% |
| Ambient Temperature (°C) | 0.58% |
| Atmospheric Humidity (%) | 0.58% |

Soil moisture resistance was the most influential feature in the Random Forest model.

*Note: The reported results are based on the current train-test evaluation and should be further validated to rule out data leakage and overfitting.*

```

## How to Run

1. Clone or download this repository.
2. Open the `.ipynb` notebook using Google Colab or Jupyter Notebook.
3. Install the required libraries if they are not already available.
4. Load the dataset in the notebook.
5. Execute the notebook cells sequentially to reproduce the analysis and model evaluation.

## Project Outcome

This project demonstrates the application of supervised machine learning classification techniques to an agricultural irrigation problem, covering data exploration, preprocessing, model training and performance evaluation.
