

# Female Diabetes Detection Using XGBoost and ANNs

## 📌 Project Overview

This project focuses on **predicting diabetes in female patients** using machine learning and deep learning techniques.
Two models are implemented and compared:

* **XGBoost Classifier**
* **Artificial Neural Networks (ANNs)**

The aim is to analyze medical features, preprocess the data, train robust models, and evaluate their performance for accurate diabetes detection.

---

## 📂 Dataset Description

The dataset contains medical diagnostic measurements for female patients.
Typical features include:

* Pregnancies
* Glucose level
* Blood pressure
* Skin thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

**Target Variable:**

* `0` → Non-diabetic
* `1` → Diabetic

> Dataset is commonly based on the **PIMA Indians Diabetes Dataset**.

---

## ⚙️ Technologies & Libraries Used

* **Python**
* **NumPy**
* **Pandas**
* **Matplotlib / Seaborn**
* **Scikit-learn**
* **XGBoost**
* **TensorFlow / Keras**

---

## 🧠 Models Implemented

### 1️⃣ XGBoost Classifier

* Gradient boosting-based ensemble model
* Handles non-linearity and feature interactions well
* Tuned for better accuracy and performance

### 2️⃣ Artificial Neural Network (ANN)

* Multi-layer perceptron architecture
* Uses dense layers with activation functions
* Trained using backpropagation and optimized loss functions

---

## 🔄 Workflow

1. **Data Loading**
2. **Exploratory Data Analysis (EDA)**
3. **Data Preprocessing**

   * Handling missing values
   * Feature scaling
   * Train-test split
4. **Model Training**

   * XGBoost
   * ANN
5. **Model Evaluation**

   * Accuracy
   * Confusion matrix
   * Classification report
6. **Performance Comparison**

---

## 📊 Evaluation Metrics

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

These metrics help in understanding both **model correctness** and **medical reliability**.

---

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```
2. Install required dependencies:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow
   ```
3. Open the notebook:

   ```bash
   jupyter notebook female_diabetes_detection_using_XGBOOST_and_ANNs.ipynb
   ```
4. Run all cells sequentially.

---

## 📈 Results

* Both models successfully predict diabetes with good accuracy.
* **XGBoost** generally performs better on structured tabular data.
* **ANN** captures complex patterns but may require careful tuning.

---

## 🔮 Future Improvements

* Hyperparameter tuning using GridSearch or Bayesian Optimization
* Adding more medical features
* Using cross-validation
* Deploying the model as a web application

---

## 📜 Conclusion

This project demonstrates how **machine learning and deep learning models** can be effectively used for **medical diagnosis support systems**, specifically for female diabetes detection.

---

## 👩‍💻 Author

**Aishlee Joshi**

