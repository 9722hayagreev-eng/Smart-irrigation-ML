# Smart Irrigation Prediction Using Machine Learning

## About the Project

This project focuses on predicting irrigation requirements using machine learning classification algorithms.

The objective is to use agricultural data to predict whether irrigation is required, supporting smarter and more efficient water management.

## Project Workflow

1. Data loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Train-test splitting
5. Model training
6. Model evaluation and comparison
7. Feature importance analysis

## Machine Learning Algorithms

- K-Nearest Neighbors (KNN)
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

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

## Technologies Used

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
├── ml_proj.ipynb
└── README.md
```

## How to Run

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Install the required libraries using `pip install -r requirements.txt`.
4. Load the dataset.
5. Run the notebook cells sequentially.

## Project Outcome

This project demonstrates the application of supervised machine learning classification techniques to an agricultural irrigation problem, covering data exploration, preprocessing, model training, evaluation and feature importance analysis.
