# Diabetes Prediction using Machine Learning

## 📌 Project Overview

This project uses **Machine Learning** to predict whether a person is diabetic based on various medical attributes. The model is trained on the **PIMA Indians Diabetes Dataset** using the **Support Vector Machine (SVM)** algorithm.

The objective of this project is to build a classification model that can assist in identifying individuals who may have diabetes based on diagnostic measurements.

---

## 📂 Dataset

* **Dataset:** PIMA Indians Diabetes Dataset
* **Number of Features:** 8
* **Target Variable:** `Outcome`

  * `0` → Non-Diabetic
  * `1` → Diabetic

### Features

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Scikit-learn
* Google Colab

---

## 🤖 Machine Learning Algorithm

* Support Vector Machine (SVM)
* Kernel: RBF (Radial Basis Function)

---

## ⚙️ Project Workflow

1. Load the dataset
2. Perform data analysis
3. Balance the dataset using random sampling
4. Separate features and target labels
5. Standardize the data using `StandardScaler`
6. Split the dataset into training and testing sets
7. Train the SVM classifier
8. Evaluate the model using Accuracy Score
9. Predict whether a person is diabetic using new input data


## 📊 Model Performance

* **Algorithm:** Support Vector Machine (SVM)
* **Kernel:** RBF
* **Evaluation Metric:** Accuracy Score

**Training Accuracy:** 0.8294392523364486

**Testing Accuracy:** 0.7314814814814815

---

## 🔮 Prediction

The trained model accepts eight medical parameters as input and predicts whether the person is:

* **Non-Diabetic (0)**
* **Diabetic (1)**

---

## 📚 Learning Outcomes

Through this project, I learned:

* Data exploration using Pandas
* Handling class imbalance through sampling
* Data standardization using `StandardScaler`
* Splitting data into training and testing sets
* Training an SVM classifier
* Evaluating classification models using Accuracy Score
* Building a predictive system for new patient data

---

## 👩‍💻 Author

**Sai Praseeda**


