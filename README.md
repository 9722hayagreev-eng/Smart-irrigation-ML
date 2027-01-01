# Smart Irrigation Prediction Using Machine Learning

## About the Project

This project focuses on predicting irrigation requirements using machine learning classification algorithms.

The objective is to use agricultural data to predict whether irrigation is required, helping support smarter and more efficient water management.

## Project Workflow

1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Train-Test Split
6. Model Training
7. Model Evaluation

## Machine Learning Algorithms

- K-Nearest Neighbors (KNN)
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

## Model Performance

| Model | Accuracy |
|---|---:|
| KNN | 94.80% |
| Logistic Regression | 100% |
| Decision Tree | 100% |
| Random Forest | 100% |

## Confusion Matrix

| | Predicted Negative | Predicted Positive |
|---|---:|---:|
| Actual Negative | 470 | 0 |
| Actual Positive | 0 | 702 |

## Feature Importance

| Feature | Importance |
|---|---:|
| Soil Moisture Resistance (Ohm) | 98.84% |
| Ambient Temperature (°C) | 0.58% |
| Atmospheric Humidity (%) | 0.58% |

Soil moisture resistance was the most influential feature in the Random Forest model.

*Note: The reported results should be further validated to rule out data leakage and overfitting.*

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
Smart-irrigation-ML/
├── ml_proj.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone or download this repository.
2. Open `ml_proj.ipynb` using Google Colab or Jupyter Notebook.
3. Install dependencies using `pip install -r requirements.txt`.
4. Load the dataset.
5. Run the notebook cells sequentially.

## Project Outcome

This project demonstrates the application of supervised machine learning classification techniques to an agricultural irrigation problem, covering data exploration, preprocessing, model training and performance evaluation.
