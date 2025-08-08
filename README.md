# 📊 Job Satisfaction Criteria Prediction

## 🧩 Overview  
This project analyzes survey data to **predict job satisfaction** using machine learning models. The pipeline includes:  
- Data cleaning  
- Exploratory Data Analysis (EDA)  
- Feature engineering  
- Model building (Logistic Regression, Decision Tree, AdaBoost)  
- Model comparison and evaluation  

The goal is to identify key factors that influence job satisfaction.

---

## 📁 Project Structure  
- `finalcode_jobsatisfcation.py` – Main script for data processing, EDA, modeling  
- `Survey_Data.xlsx` – Survey dataset used for the analysis  
- `ML Project PPT.pdf` – Project presentation slides  

---

## 📄 Data Description  
The dataset contains responses from a job satisfaction survey.  
- **Features**: Demographic info, job experience, satisfaction metrics  
- **Target variable**: `Rate your overall Job Satisfaction`

---

## 🔄 Workflow

### 1️⃣ Data Loading & Cleaning
- Load Excel file  
- Drop unnecessary columns (e.g., `Name`)  
- Handle missing values and outliers using **Z-score filtering**

---

### 2️⃣ Exploratory Data Analysis (EDA)
- Analyze unique values for categorical columns  
- Visualize numerical features: boxplots, histograms  
- Pie charts for categorical data  
- Count plots for target variable comparison  

📷 **EDA Visuals (replace with actual image paths):**  
![Boxplot](path/to/eda_boxplot.png)  
![Histogram](path/to/eda_histogram.png)  
![Pie Chart](path/to/eda_piechart.png)  

---

### 3️⃣ Feature Engineering
- One-hot encode categorical features  
- Label encode the target  
- Remove multicollinearity using **Variance Inflation Factor (VIF)**  
- Select features based on p-values from **OLS regression**

---

### 4️⃣ Correlation Analysis
- Generate correlation heatmap to identify key relationships

📷 **Heatmap (replace with actual image path):**  
![Correlation Heatmap](path/to/correlation_heatmap.png)  

---

### 5️⃣ Model Building & Evaluation

#### ✅ Logistic Regression
- Train/Test Split with Cross-Validation  
- Model training and prediction  
- Confusion matrix and classification metrics  
- Feature importance analysis

#### 🌳 Decision Tree Classifier
- Hyperparameter tuning using `GridSearchCV`  
- Model training and evaluation  
- Feature importance and confusion matrix

#### ⚡ AdaBoost Classifier
- Uses Decision Tree as base estimator  
- Hyperparameter tuning  
- Model training and evaluation  
- Feature importance and confusion matrix

📷 **Model Evaluation Visuals (replace with actual image paths):**  
![Logistic Regression Confusion Matrix](path/to/logreg_confusion_matrix.png)  
![Decision Tree Feature Importance](path/to/dt_feature_importance.png)  
![AdaBoost Feature Importance](path/to/adaboost_feature_importance.png)  

---

### 6️⃣ Model Comparison
- Compare model performance based on:
  - Accuracy
  - Precision
  - Recall
  - F1 Score  
- Misclassification analysis for each model

---

## ▶️ How to Run

1. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn statsmodels openpyxl
   ```
2. Place `Survey_Data.xlsx` in the same directory as the script.
3. Run the script:
   ```
   python finalcode_jobsatisfcation.py
   ```
4. Review the generated plots and printed evaluation metrics.

## Note
- Ensure Survey_Data.xlsx remains confidential if it contains any sensitive information