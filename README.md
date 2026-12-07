# Water Quality Prediction and Analysis

### Water Potability Prediction Using Machine Learning

## 1. Project Overview

This project uses Machine Learning to predict whether water is potable (safe for drinking according to the dataset's classification) or non-potable based on its physicochemical properties.

Three classification algorithms are implemented and compared:
- Logistic Regression
- Decision Tree
- Random Forest

## 2. Problem Statement

Water quality is an important factor for public health. This project analyzes water quality measurements and builds machine learning models to classify water samples as potable or non-potable.

## 3. Dataset Description

The dataset contains 3,276 water samples and 10 columns.

**Input features:**
- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

**Target variable:**
- Potability: 0 = Non-potable, 1 = Potable

The dataset contains missing values in pH, Sulfate, and Trihalomethanes. These are handled using median imputation.

## 4. Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib
- GitHub

## 5. Project Workflow

1. Load and understand the dataset.
2. Perform data cleaning and exploratory data analysis.
3. Visualize the data using charts and a correlation heatmap.
4. Separate input features and target variable.
5. Split the dataset into training and testing sets (80:20).
6. Handle missing values using median imputation.
7. Apply feature scaling for Logistic Regression.
8. Train three machine learning models.
9. Evaluate models using accuracy, precision, recall, F1-score, and confusion matrices.
10. Analyze feature importance and test a sample prediction.
11. Save trained models using Joblib.

## 6. Model Performance

The models were evaluated on the test dataset.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 60.98% | 0.0000 | 0.0000 | 0.0000 |
| Decision Tree | 59.60% | 0.4813 | 0.4531 | 0.4668 |
| Random Forest | 66.31% | 0.6446 | 0.3047 | 0.4138 |

**Observations:**
- Random Forest achieved the highest accuracy and precision.
- Decision Tree achieved the highest recall and F1-score among the three models.
- Logistic Regression predicted all test samples as non-potable and failed to identify the potable class.
- The models show different performance trade-offs.

## 7. Saved Models

The trained models are saved as `.pkl` files using Joblib:

- `logistic_regression.pkl`
- `decision_tree.pkl`
- `random_forest.pkl`

These files contain the trained preprocessing and classification pipelines.

## 8. Sample Prediction

A sample from the test dataset was used to demonstrate prediction.

- Actual class: Potable (1)
- Predicted class: Non-potable (0)

This example shows that the model can make incorrect predictions.

## 9. Limitations

- The dataset contains missing values.
- The target classes are not equally distributed.
- Model predictions are not always correct.
- The results depend on the available dataset and selected algorithms.
- This project is an educational machine learning project. Predictions should not be treated as laboratory confirmation of drinking-water safety.

## 10. How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   `pip install -r requirements.txt`

3. Open `Water_Quality_Predictions.ipynb` in Google Colab or Jupyter Notebook.
4. Make sure `water_potability.csv` is available in the working directory.
5. Run the notebook cells in order.

## 11. Repository Files

- `Water_Quality_Predictions.ipynb` – Project implementation and analysis.
- `water_potability.csv` – Dataset.
- `logistic_regression.pkl` – Trained Logistic Regression pipeline.
- `decision_tree.pkl` – Trained Decision Tree pipeline.
- `random_forest.pkl` – Trained Random Forest pipeline.
- `requirements.txt` – Required Python libraries.

---

**Project:** Water Quality Prediction and Analysis  
**Purpose:** Educational Machine Learning Project
