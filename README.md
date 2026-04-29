# 🌳 Decision Tree Classification using Iris Dataset

## 📌 Project Overview

This project demonstrates the implementation of a **Decision Tree Classifier** using the famous Iris Dataset.
The goal is to classify iris flowers into three species based on their features.

---

## 📊 Dataset Information

The dataset contains the following features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

### 🎯 Target Variable

* Species:

  * Setosa
  * Versicolor
  * Virginica

> Dataset Source: Kaggle (Iris.csv)

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## 📁 Project Structure

```
project_folder/
│
├── decision_tree_iris.py
├── Iris.csv
├── README.md
```

---

## 🚀 How to Run the Project

### 1️⃣ Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn
```

### 2️⃣ Run the Program

```bash
python decision_tree_iris.py
```

---

## 🔍 Implementation Steps

1. Import required libraries
2. Load the dataset using Pandas
3. Perform data preprocessing (remove unnecessary columns)
4. Split dataset into training and testing sets
5. Train the Decision Tree model
6. Make predictions
7. Evaluate model accuracy
8. Visualize the decision tree

---

## 🌿 Algorithm Used

### Decision Tree Classifier

A Decision Tree is a supervised machine learning algorithm used for classification and regression tasks.

* Uses **Gini Index** or **Entropy** for splitting
* Creates a tree-like structure of decisions
* Easy to interpret and visualize

---

## 📈 Output

* Model Accuracy
* Classification Report (Precision, Recall, F1-score)
* Decision Tree Visualization

---

## ✅ Sample Result

* Accuracy: ~90% to 100% (depending on split)

---

## 🎯 Applications

* Medical diagnosis
* Classification problems
* Pattern recognition
* Decision-making systems

---

## 🔥 Future Improvements

* Use larger datasets
* Apply pruning techniques
* Compare with other algorithms (SVM, Random Forest)
* Hyperparameter tuning

---

