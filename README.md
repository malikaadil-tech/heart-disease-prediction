# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting the presence of heart disease using Machine Learning classification algorithms. The objective is to analyze patient medical data, preprocess the dataset, perform feature engineering, train multiple machine learning models, evaluate their performance, and identify the best model for heart disease prediction.

The project follows a complete machine learning workflow, including data preprocessing, feature engineering, model training, evaluation, and model comparison.

---

## 🎯 Objectives

* Load and preprocess the Heart Disease dataset.
* Perform feature engineering using correlation analysis.
* Train multiple machine learning classification models.
* Compare model performance using standard evaluation metrics.
* Identify the best-performing model for heart disease prediction.

---

## 📂 Dataset

**Dataset Name:** Heart Disease Dataset

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset

The dataset contains **1025 patient records** with 14 clinical features, including age, sex, chest pain type, resting blood pressure, cholesterol level, fasting blood sugar, resting ECG results, maximum heart rate achieved, exercise-induced angina, ST depression, slope, number of major vessels, thalassemia, and a target variable indicating the presence or absence of heart disease.

---

## 🛠️ Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 📊 Project Workflow

### 1. Data Preprocessing

* Loaded the dataset
* Explored dataset structure and summary statistics
* Checked for missing values
* Removed duplicate records
* Verified data types
* Split the dataset into training (80%) and testing (20%) sets

### 2. Feature Engineering

* Correlation Matrix
* Correlation Heatmap
* Correlation with Target Variable
* Feature Scaling using StandardScaler

### 3. Machine Learning Models

The following classification algorithms were trained:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

### 4. Model Evaluation

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## 📈 Model Performance

| Model               |  Accuracy | Precision |    Recall |  F1-Score |
| ------------------- | --------: | --------: | --------: | --------: |
| Logistic Regression |     77.0% |     70.3% |     89.7% |     78.8% |
| Decision Tree       |     73.8% |     74.1% |     69.0% |     71.4% |
| **Random Forest**   | **83.6%** | **78.8%** | **89.7%** | **83.9%** |

---

## 🏆 Best Model

Based on the evaluation results, the **Random Forest Classifier** achieved the best overall performance.

**Performance Metrics:**

* **Accuracy:** 83.6%
* **Precision:** 78.8%
* **Recall:** 89.7%
* **F1-Score:** 83.9%

The Random Forest model performed better because it combines multiple decision trees, reducing overfitting and improving prediction accuracy on unseen data.

---

## 📁 Repository Structure

```text
heart-disease-prediction/
│
├── Heart_Disease_Prediction.ipynb
├── heart.csv
└── README.md
```

---

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/heart-disease-prediction.git
```

2. Navigate to the project directory.

```bash
cd heart-disease-prediction
```

3. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Open the notebook in **Google Colab** or **Jupyter Notebook**.

5. Run all cells from top to bottom.

---

## 🔍 Key Findings

* The dataset contains no missing values and was suitable for machine learning after removing duplicate records.
* Correlation analysis identified **Chest Pain Type (cp)**, **Maximum Heart Rate (thalach)**, **Exercise-Induced Angina (exang)**, **Oldpeak**, and **Number of Major Vessels (ca)** as the features most strongly associated with heart disease.
* Three machine learning models were trained and evaluated using standard classification metrics.
* Random Forest achieved the highest Accuracy and F1-Score, making it the best-performing model.
* The results demonstrate that machine learning can effectively support early heart disease prediction using patient clinical data.

---

## 🔮 Future Improvements

* Perform Hyperparameter Tuning using GridSearchCV or RandomizedSearchCV.
* Apply Cross Validation for more reliable model evaluation.
* Plot ROC Curve and calculate AUC Score.
* Visualize Feature Importance using Random Forest.
* Add Explainable AI techniques such as SHAP or LIME.
* Deploy the trained model using Streamlit or Flask.
# heart-disease-prediction
