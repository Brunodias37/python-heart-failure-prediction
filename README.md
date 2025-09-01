# 🫀 Heart Failure Prediction with Python Machine Learning

A Jupyter Notebook project for predicting heart failure outcomes using Python. Includes exploratory data analysis (EDA), model training (KNN, Random Forest, MLP), performance evaluation, and rich visualizations.

## 🧠 Overview

This project was developed as part of the **Artificial Intelligence** course, with the goal of applying machine learning techniques to predict heart failure outcomes. Using the Heart Failure Prediction dataset, the notebook guides you through data exploration, preprocessing, model training, and evaluation.

Key steps include:

- **Exploratory Data Analysis (EDA)**: Identifying missing data, visualizing distributions, and understanding feature relationships  
- **Data Preprocessing**: Including optional one-hot encoding for categorical variables  
- **Model Training & Evaluation**:
  - K-Nearest Neighbors (KNN)
  - Random Forest
  - Multi-Layer Perceptron (MLP)
- **Performance Metrics**: Accuracy, confusion matrices, cross-validation, and classification reports

---

## 📚 Table of Contents

- [Overview](#overview)  
- [Technologies Used](#technologies-used)  
- [Project Structure](#project-structure)  
- [Installation & Setup](#installation--setup)  
- [Running the Project](#running-the-project)  
- [Notebook Highlights](#notebook-highlights)  
- [Results](#results)  
- [Future Improvements](#future-improvements)  
- [References](#references)  
- [License](#license)  
- [Author](#author)

---

## 🧠 Overview

This project analyzes the Heart Failure Prediction dataset and applies machine learning techniques to predict heart disease. Key steps include:

- **Exploratory Data Analysis (EDA)**: Identifying missing data, visualizing distributions, and understanding feature relationships  
- **Data Preprocessing**: Including optional one-hot encoding for categorical variables  
- **Model Training & Evaluation**:
  - K-Nearest Neighbors (KNN)
  - Random Forest
  - Multi-Layer Perceptron (MLP)
- **Performance Metrics**: Accuracy, confusion matrices, cross-validation, and classification reports

---

## 🛠️ Technologies Used

- **Python**
- **Libraries**:
  - Data manipulation: `pandas`, `numpy`
  - Visualization: `matplotlib`, `seaborn`, `plotly.express`
  - Machine learning: `scikit-learn`
  - Confusion matrix visualization: `yellowbrick`

---

## 📁 Project Structure

```
├── notebooks/
│   └── HeartFailurePrediction.ipynb
├── data/
│   └── heart.csv
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation & Setup

1. Clone the repository:
   ```bash
   git clone <REPOSITORY_URL>
   cd <REPO_FOLDER>
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # macOS/Linux
   source venv/bin/activate
   # Windows
   venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

---

## ▶️ Running the Project

Launch Jupyter Notebook and open the analysis:

```bash
jupyter notebook notebooks/HeartFailurePrediction.ipynb
```

Execute the cells sequentially to follow the analysis, train models, and view results.

---

## 🔍 Notebook Highlights

1. **Data Loading**  
   - Reads `heart.csv` and previews data  
   - Converts object columns to `string` type  

2. **EDA**  
   - Heatmap of missing values  
   - Pie charts for categorical features  
   - Boxplot: `Age` vs. `HeartDisease`  
   - Histogram + KDE for age distribution  

3. **Modeling – KNN**  
   - Feature selection and train/test split  
   - Train `KNeighborsClassifier(n_neighbors=10)`  
   - Evaluate with accuracy and confusion matrix  

4. **One-Hot Encoding**  
   - Apply encoding and retrain KNN  

5. **Cross-Validation – KNN**  
   - Use `KFold(n_splits=30)`  
   - Test robustness with varying `random_state`  

6. **Random Forest**  
   - Train `RandomForestClassifier(n_estimators=40, criterion='entropy', max_depth=4)`  
   - Visualize confusion matrix with Yellowbrick  
   - Cross-validation with `KFold(n_splits=50)`  

7. **MLP Classifier**  
   - Train basic `MLPClassifier`  
   - Evaluate and visualize confusion matrix with Seaborn  

---

## 📊 Results

| Model            | Test Accuracy |
|------------------|---------------|
| KNN              | 77.72%        |
| Random Forest    | 100.00%       |
| Neural Network   | 97.83%        |

*Each model includes visual confusion matrices to assess misclassifications.*

---

## 🚀 Future Improvements

- Hyperparameter tuning for all models  
- Feature engineering and selection  
- Integration with a web interface (e.g., Streamlit)  
- Model explainability using SHAP or LIME  

---

## 📎 References

- [Heart Failure Prediction Dataset – Kaggle](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)

---
