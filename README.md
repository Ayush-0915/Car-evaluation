# 🚗 Car Evaluation using Decision Tree Classifier

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Machine Learning](https://img.shields.io/badge/ML-Classification-green)
![Model](https://img.shields.io/badge/Model-Decision%20Tree-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## 📌 Project Overview
This project builds a **Decision Tree Classifier** to evaluate cars based on features like price, maintenance cost, safety, and capacity.

It demonstrates a complete **Machine Learning workflow**, including preprocessing, model training, evaluation, and visualization.

---

## 🎯 Objectives
- Analyze categorical dataset  
- Apply encoding techniques  
- Train Decision Tree model  
- Evaluate performance  
- Visualize decision tree  

---

## 📂 Dataset

The dataset contains the following attributes:

| Feature   | Description |
|----------|------------|
| buying   | Buying price |
| maint    | Maintenance cost |
| doors    | Number of doors |
| persons  | Capacity |
| lug_boot | Luggage size |
| safety   | Safety level |
| class    | Car evaluation (target) |

---

## ⚙️ Tech Stack
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Category Encoders  

---

## 🧠 Methodology

### 1. Data Preprocessing
- Loaded dataset using Pandas  
- Checked missing values  
- Explored categorical features  

### 2. Encoding
- Ordinal Encoding for input features  
- Label Encoding for target  

### 3. Train-Test Split
- 67% training / 33% testing  

### 4. Model Training
- Algorithm: Decision Tree Classifier  
- Criterion: Gini Index  

### 5. Evaluation
- Accuracy Score  
- Training vs Testing comparison  

### 6. Visualization
- Decision tree plotted using `plot_tree()`  

---

## 📊 Results
- Model achieved good accuracy  
- Clear decision-making structure  
- Easy interpretability  

---

## 🚀 How to Run

### 1. Install Dependencies
```bash
pip install pandas numpy scikit-learn matplotlib seaborn category_encoders

2. Run Notebook
jupyter notebook

📁 Project Structure
Car-evaluation/
│── Decision-tree classifier.ipynb
│── car_evaluation.csv
│── README.md

🔮 Future Improvements
	•	Hyperparameter tuning
	•	Random Forest implementation
	•	Model deployment (Streamlit)
	•	UI dashboard

⸻

📚 Concepts Used
	•	Classification
	•	Decision Trees
	•	Gini Index
	•	Feature Encoding

⸻

👨‍💻 Author

Ayush Singh
B.Tech AI Student

⸻

⭐ Acknowledgment

Dataset inspired by UCI Machine Learning Repository

⸻
