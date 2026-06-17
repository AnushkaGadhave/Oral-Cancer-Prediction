# 🩺 Oral Cancer Prediction Using Machine Learning

## 📌 Project Overview

Early detection of oral cancer plays a vital role in improving treatment outcomes and increasing patient survival rates. This project focuses on building a machine learning-based classification system that predicts the likelihood of oral cancer using patient demographic information, lifestyle habits, medical history, and clinical factors.

The project includes comprehensive data preprocessing, exploratory data analysis (EDA), feature engineering, model training, hyperparameter tuning, and comparative evaluation of multiple machine learning algorithms.

---

## 🎯 Objectives

* Analyze the oral cancer dataset through detailed exploratory data analysis.
* Identify important patterns and relationships among clinical and lifestyle factors.
* Convert categorical variables into machine-learning-friendly numerical representations.
* Train multiple classification algorithms for oral cancer prediction.
* Compare model performance and identify the best-performing classifier.
* Demonstrate a complete end-to-end machine learning workflow.

---

## 📊 Dataset Information

The dataset used in this project was obtained from Kaggle and contains patient information related to oral cancer diagnosis.

### Dataset Source

https://www.kaggle.com/datasets/ankushpanday2/oral-cancer-prediction-dataset

Please download the dataset from Kaggle and place it in the appropriate directory before executing the notebook.

---

## 📁 Dataset Features

The dataset contains information such as:

* Age
* Gender
* Tobacco Use
* Alcohol Consumption
* HPV Infection
* Betel Quid Use
* Family History of Cancer
* Poor Oral Hygiene
* Oral Lesions
* White or Red Patches in Mouth
* Difficulty Swallowing
* Compromised Immune System
* Cancer Stage
* Treatment Type
* Various demographic and clinical attributes

**Target Variable:**

* `Oral Cancer (Diagnosis)`

  * 0 → No
  * 1 → Yes

---

## 🔍 Exploratory Data Analysis (EDA)

Several visualizations were performed to better understand the dataset:

* Distribution of the target variable
* Age distribution
* Gender distribution
* Correlation heatmap
* Tobacco Use vs Oral Cancer Diagnosis
* Alcohol Consumption vs Oral Cancer Diagnosis
* HPV Infection vs Oral Cancer Diagnosis
* Betel Quid Use vs Oral Cancer Diagnosis
* Cancer Stage distribution
* Treatment Type by Cancer Stage
* Confusion Matrix visualization for all trained models

These analyses helped identify trends, relationships, and potential risk factors present in the dataset.

---

## ⚙️ Data Preprocessing

The following preprocessing steps were performed before model training:

* Duplicate record analysis
* Removal of unnecessary columns (e.g., ID)
* One-Hot Encoding for categorical variables
* Binary mapping of the target variable
* Feature engineering
* Removal of potential data leakage features
* Train-Test Split (80%-20%)
* Standardization of numerical features using StandardScaler

---

## 🤖 Machine Learning Models Implemented

The following supervised classification algorithms were trained and evaluated:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. XGBoost Classifier

Each model was evaluated using:

* Accuracy Score
* Classification Report
* Confusion Matrix

Hyperparameter tuning was performed using `RandomizedSearchCV` to improve model performance.

---

## 🛠️ Technologies and Libraries Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost

---

## 📈 Machine Learning Workflow

1. Import dataset
2. Data cleaning
3. Exploratory Data Analysis (EDA)
4. Feature engineering
5. One-hot encoding
6. Data leakage removal
7. Train-test split
8. Feature scaling
9. Model training
10. Hyperparameter tuning
11. Performance evaluation
12. Model comparison

---

## 📌 Key Findings

* The dataset is nearly balanced with respect to the target variable.
* Tobacco use exhibits a stronger association with oral cancer diagnosis compared to several other lifestyle factors.
* Data leakage features were identified and removed before model training to ensure a fair evaluation.
* Among the evaluated models, Random Forest achieved the highest accuracy, although all models produced similar overall performance, highlighting the challenging nature of the prediction task.

---

## 🚀 Future Improvements

* Incorporate larger and more diverse clinical datasets.
* Perform advanced feature engineering.
* Explore deep learning techniques.
* Apply feature selection methods.
* Improve predictive performance using ensemble learning and optimized hyperparameters.

---

## ⚠️ Note

This project was developed using **Google Colab**. Some dataset paths use the `/content/` directory, which is the default upload location in Colab.

If running the notebook locally, update the dataset paths according to your local file structure.

The dataset itself is **not included** in this repository. Please download it from the Kaggle link provided above before executing the notebook.

---

## 📜 License

This repository contains the project implementation only. The dataset belongs to its respective owner on Kaggle and is subject to the original dataset license and terms of use.
