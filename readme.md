# 🤖 Breast Cancer Classification using Machine Learning

## 📌 Project Overview

This project demonstrates a complete Machine Learning Classification workflow using the Breast Cancer Wisconsin Dataset. The project focuses on evaluating classification models using various performance metrics and visualization techniques.

The implementation includes:

- Logistic Regression
- Decision Tree Classifier
- Confusion Matrix Analysis
- Classification Report
- ROC Curve & AUC Score
- Model Accuracy Comparison
- Visualization Generation

The project also demonstrates how to compare multiple classification models and evaluate their performance effectively. :contentReference[oaicite:0]{index=0}

---

# 📊 Dataset Information

## Dataset
Breast Cancer Wisconsin Dataset

## Total Records
569

## Features
30 numerical features

---

# 🎯 Target Variable

## Diagnosis

- 0 → Malignant
- 1 → Benign

---

# 🔑 Models Used

## 1️⃣ Logistic Regression

Used as the primary classification model.

### Features

- Binary classification
- Probability prediction
- Stable performance
- Low overfitting risk
- Works well with scaled data

---

## 2️⃣ Decision Tree Classifier

Used for model comparison.

### Features

- Easy to interpret
- Handles non-linear relationships
- No scaling required
- Useful for understanding overfitting

---

# ⚙️ Workflow

## 1️⃣ Data Loading

Dataset loaded using:

```python
from sklearn.datasets import load_breast_cancer
```

Converted into pandas DataFrame for processing.

---

## 2️⃣ Data Preprocessing

- Train-Test Split (80/20)
- Feature Scaling using StandardScaler
- Stratified splitting to preserve class balance

---

## 3️⃣ Logistic Regression Training

Model trained using:

```python
LogisticRegression(max_iter=1000)
```

### 📌 Tasks Performed

- Model fitting
- Prediction generation
- Accuracy calculation
- Confusion matrix generation
- Classification report generation
- ROC Curve plotting
- AUC Score calculation

---

## 4️⃣ Confusion Matrix Analysis

Generated confusion matrix to evaluate prediction performance.

### 📌 Sample Output

```text
[[41  1]
 [ 1 71]]
```

### 📌 Interpretation

- 41 correct malignant predictions
- 71 correct benign predictions
- Only 2 incorrect predictions

---

# 📊 Logistic Regression Performance

| Metric | Value |
|---|---|
| Accuracy | 0.98 |
| Precision | 0.98 - 0.99 |
| Recall | 0.98 - 0.99 |
| F1-score | 0.98 - 0.99 |
| AUC Score | 0.995 |

---

# 5️⃣ ROC Curve & AUC Analysis

Generated ROC Curve using:

```python
roc_curve()
```

Calculated AUC Score using:

```python
roc_auc_score()
```

### 📌 Observation

- ROC Curve close to top-left corner
- AUC Score near 1.0
- Excellent classification capability

---

# 6️⃣ Decision Tree Classifier

Model trained using:

```python
DecisionTreeClassifier(random_state=42)
```

### 📌 Purpose

- Compare model performance
- Analyze generalization capability
- Understand overfitting behavior

---

# 📊 Decision Tree Performance

| Metric | Value |
|---|---|
| Accuracy | 0.91 |
| Precision | 0.85 - 0.96 |
| Recall | 0.90 - 0.93 |
| F1-score | 0.89 - 0.93 |

---

# 7️⃣ Model Comparison

| Model | Accuracy | Performance |
|---|---|---|
| Logistic Regression | 0.98 | Excellent |
| Decision Tree | 0.91 | Good |

### 📌 Observation

Logistic Regression performed better than Decision Tree on this dataset because the dataset is relatively linearly separable.

Decision Tree showed slightly lower generalization performance.

---

# 📊 Visualizations Generated

The project automatically generates:

- Confusion Matrix Heatmap
- ROC Curve Graph
- Model Accuracy Comparison Graph

---

# 🖼️ Generated Image Files

```text
confusion_matrix.png
roc_curve.png
model_comparison.png
```

---

# 🧠 Key Concepts Learned

- Classification vs Regression
- Logistic Regression
- Decision Tree Classification
- Feature Scaling
- Confusion Matrix
- Precision, Recall, F1-score
- ROC Curve
- AUC Score
- Model Evaluation
- Classification Metrics
- Model Comparison

---

# 🛠️ Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# 📦 Requirements

```txt
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

---

# ▶️ Installation

## Create Virtual Environment

### Windows

```bash
python -m venv venv
```

### Linux / Mac

```bash
python3 -m venv venv
```

---

# ▶️ Activate Virtual Environment

### Windows CMD

```bash
venv\Scripts\activate
```

### Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

### Linux / Mac

```bash
source venv/bin/activate
```

---

# ▶️ Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run Project

```bash
python main.py
```

---

# 📈 Final Results

| Metric | Logistic Regression | Decision Tree |
|---|---|---|
| Accuracy | 98% | 91% |
| AUC Score | 0.995 | Lower |
| Generalization | Better | Moderate |
| Overfitting Risk | Low | Higher |

---

# ✅ Conclusion

Logistic Regression achieved excellent classification performance on the Breast Cancer Wisconsin Dataset.

The model achieved:

- 98% accuracy
- 0.995 AUC Score
- Only 2 incorrect predictions

Decision Tree also performed well but showed lower performance compared to Logistic Regression.

Therefore, Logistic Regression was selected as the final model for this classification problem.

---

# 📄 License

This project is for educational and learning purposes.