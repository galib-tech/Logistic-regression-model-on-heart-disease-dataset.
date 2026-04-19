# Logistic-regression-model-on-heart-disease-dataset.


🔍 **Heart Disease Prediction using Logistic Regression — A Data Science Approach**

In this project, I explored how machine learning can be applied to predict the likelihood of heart disease based on patient health data. The goal was to build a reliable classification model while understanding the data through visualization and analysis.

---

## 📊 Dataset Overview

The dataset contains multiple medical attributes such as age, sex, chest pain type, cholesterol levels, and more. These features help determine whether a patient is likely to have heart disease.

---

## 🧹 Data Preprocessing

Before building the model, several preprocessing steps were performed:

* Checked for missing values
* Converted categorical variables into numeric form
* Scaled the features to ensure uniform contribution
* Split the dataset into training and testing sets

These steps are critical to ensure the model performs accurately and fairly.

---

## 📈 Exploratory Data Analysis (EDA)

### 1. Distribution Plots

Distribution plots were used to understand how individual features (like age, cholesterol, etc.) are spread across the dataset.

👉 Insight:
Some features showed skewness, indicating the presence of outliers or uneven distribution.

---

### 2. Correlation Heatmap

A heatmap was used to visualize relationships between variables.

👉 Insight:

* Certain features had strong correlations with the target variable
* Some features were highly correlated with each other, which may affect model performance

---

### 3. Count Plots

Count plots helped visualize the frequency of categorical variables such as gender or chest pain type.

👉 Insight:

* Clear imbalance or patterns can be observed in certain categories
* These patterns may influence prediction outcomes

---

## 🤖 Model Building: Logistic Regression

A Logistic Regression model was used because the problem is a binary classification task (heart disease: yes/no).

### Why Logistic Regression?

* Simple and interpretable
* Works well for binary classification
* Provides probability-based predictions

---

## 📊 Model Evaluation

The model was evaluated using:

### 🔹 Confusion Matrix

This shows how well the model classified:

* True Positives
* True Negatives
* False Positives
* False Negatives

👉 Insight:
It helps understand where the model is making mistakes.

---

### 🔹 Accuracy Score

Measures overall correctness of the model.

👉 Insight:
A high accuracy indicates the model is performing well, but it should always be considered alongside other metrics.

---

### 🔹 Precision, Recall, F1-score

* **Precision** → How many predicted positives are correct
* **Recall** → How many actual positives are detected
* **F1-score** → Balance between precision and recall

👉 Insight:
These metrics give a deeper understanding beyond accuracy.

---

## 📌 Key Takeaways

* Proper data preprocessing significantly improves model performance
* Visualization helps uncover hidden patterns in the dataset
* Logistic Regression is a strong baseline model for classification problems
* Evaluation metrics must be analyzed carefully to avoid misleading conclusions

---

## 🚀 Final Thoughts

This project strengthened my understanding of:

* Data preprocessing techniques
* Feature relationships and visualization
* Model building and evaluation

Machine learning is not just about applying algorithms—it’s about understanding the data and making meaningful decisions from it.

---

💡 *I’m currently exploring more real-world datasets and building projects in Data Science and Machine Learning.*

🔗 Let’s connect and grow together!
