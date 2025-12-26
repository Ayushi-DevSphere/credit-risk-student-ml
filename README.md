# Credit Risk Analysis for Students (Finance + Data Science)

**Created by:** Ayushi Majumdar  
**GitHub:** https://github.com/Ayushi-DevSphere

---

## 📌 Project Overview
This project performs an end-to-end **credit risk analysis** using demographic, financial, and behavioral data, with a focus on **students and young borrowers**.

The objective is to identify the **key factors influencing loan default risk** through structured data cleaning, exploratory data analysis (EDA), and risk-based insights.  
Rather than focusing only on prediction, the project emphasizes **understanding why defaults occur**, which is critical in real-world financial decision-making.

---

## 📂 Dataset Description
- **Source:** Public Credit Risk Dataset (Kaggle)
- **Records:** ~32,000 borrowers
- **Target Variable:**  
  - `loan_status`  
    - 0 → Non-Default  
    - 1 → Default  

### Feature Categories
- **Demographic:** Age, home ownership  
- **Financial:** Income, loan amount, interest rate  
- **Behavioral:** Employment length, credit history  
- **Risk Metrics:** Loan-to-income ratio  

---

## 🔧 Project Workflow

### 1️⃣ Data Loading
- Imported all required Python libraries
- Loaded the dataset using Pandas
- Verified dataset shape, data types, and structure

### 2️⃣ Data Understanding & Validation
- Reviewed summary statistics and feature distributions
- Identified missing values
- Detected unrealistic values such as extremely high ages and employment lengths

### 3️⃣ Data Cleaning
- Removed records with invalid age and employment length values
- Handled missing values using **median imputation**
- Removed duplicate rows to ensure data integrity
- Reset indices for a clean and consistent dataset

### 4️⃣ Exploratory Data Analysis (EDA)
- Loan purpose distribution analysis
- Income vs default risk analysis
- Default risk comparison across age groups
- Debt-to-income (DTI) ratio impact analysis
- Employment length vs default probability
- Borrower independence analysis based on home ownership

### 5️⃣ Feature Grouping & Risk Bucketing
- Created income brackets to analyze default risk across income ranges
- Grouped debt-to-income ratios into interpretable risk categories
- Categorized borrower independence using home ownership information

### 6️⃣ Data Visualization
- Bar plots for categorical comparisons
- Histograms for numerical distribution analysis
- Comparative plots highlighting default vs non-default trends

### 7️⃣ Key Performance Indicators (KPIs)
- Overall default rate
- Default rate by income group
- Default rate by debt-to-income ratio
- Default rate by borrower independence

---

## 📊 Key Insights
- Lower-income borrowers exhibit significantly higher default risk
- High debt-to-income ratios strongly correlate with loan defaults
- Renters and non-independent borrowers carry higher credit risk
- Shorter employment history increases the probability of default
- Education and medical loan intents show comparatively higher risk

---

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## ▶️ How to Use This Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Ayushi-DevSphere/credit-risk-student-ml.git
```

### 2️⃣ Navigate to the Project Directory
```bash
cd credit-risk-student-ml
```

### 3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Run the Analysis
- Open Jupyter Notebook or VS Code
- Open the analysis notebook
- Run all cells sequentially to reproduce the results

---

## 🚀 Future Improvements
- Add machine learning classification models
- Handle class imbalance using SMOTE or class weights
- Integrate SHAP for explainable credit risk predictions
- Build a Streamlit-based credit risk scoring application

---

## 👤 Author
**Ayushi Majumdar**  
B.Tech CSE (Data Science & Analytics)  
Interested in Data Science, Machine Learning, and Financial Analytics
