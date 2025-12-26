Credit Risk Analysis for Students (Finance + Data Science)

Created by Ayushi Majumdar
GitHub: https://github.com/Ayushi-DevSphere

--------------------------------------------------

PROJECT OVERVIEW
This project performs an end-to-end credit risk analysis using demographic, financial, and behavioral data, with a focus on students and young borrowers.

The objective is to identify the key factors that influence loan default risk through structured data cleaning, exploratory data analysis (EDA), and risk-based insights. The project emphasizes understanding why defaults occur rather than only predicting outcomes.

--------------------------------------------------

DATASET DESCRIPTION
Source: Public Credit Risk Dataset (Kaggle)
Records: ~32,000 borrowers

Target Variable:
loan_status
0 = Non-Default
1 = Default

Feature Categories:
- Demographic: Age, home ownership
- Financial: Income, loan amount, interest rate
- Behavioral: Employment length, credit history
- Risk Metrics: Loan-to-income ratio

--------------------------------------------------

PROJECT WORKFLOW

1. Data Loading
- Imported required Python libraries
- Loaded the dataset using Pandas
- Verified dataset structure, datatypes, and size

2. Data Understanding & Validation
- Reviewed summary statistics and feature distributions
- Identified missing values
- Detected unrealistic values such as extremely high ages and employment lengths

3. Data Cleaning
- Removed invalid records with unrealistic age and employment length
- Handled missing values using median imputation
- Removed duplicate rows
- Reset indices to maintain dataset consistency

4. Exploratory Data Analysis (EDA)
- Loan purpose distribution analysis
- Income vs default risk analysis
- Age group risk comparison
- Debt-to-income (DTI) ratio impact analysis
- Employment length vs default probability
- Borrower independence analysis based on home ownership

5. Feature Grouping & Risk Bucketing
- Created income brackets to analyze default risk by income range
- Grouped debt-to-income ratios into interpretable categories
- Categorized borrower independence using home ownership status

6. Data Visualization
- Bar plots for categorical comparisons
- Histograms for numerical distributions
- Comparative plots highlighting default vs non-default trends

7. Key Performance Indicators (KPIs)
- Overall default rate
- Default rate by income group
- Default rate by debt-to-income ratio
- Default rate by borrower independence

--------------------------------------------------

KEY INSIGHTS
- Lower-income borrowers exhibit significantly higher default risk
- High debt-to-income ratios strongly correlate with defaults
- Renters and non-independent borrowers carry higher credit risk
- Shorter employment history increases default probability
- Education and medical loan intents show higher risk

--------------------------------------------------

TOOLS & TECHNOLOGIES
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

--------------------------------------------------

PROJECT STRUCTURE

credit-risk-student-ml/
|
|-- data/
|   |-- credit_risk_dataset.csv
|
|-- notebooks/
|   |-- credit_risk_eda_analysis.ipynb
|
|-- README.md
|-- requirements.txt

--------------------------------------------------

HOW TO USE THIS PROJECT

1. Clone the repository
git clone https://github.com/Ayushi-DevSphere/credit-risk-student-ml.git

2. Navigate to the project directory
cd credit-risk-student-ml

3. Install dependencies
pip install -r requirements.txt

4. Run the notebook
- Open Jupyter Notebook or VS Code
- Navigate to the notebooks folder
- Open credit_risk_eda_analysis.ipynb
- Run all cells sequentially

--------------------------------------------------

FUTURE IMPROVEMENTS
- Add machine learning classification models
- Handle class imbalance using SMOTE or class weights
- Add SHAP for explainable credit risk predictions
- Build a Streamlit-based credit risk scoring application

--------------------------------------------------

AUTHOR
Ayushi Majumdar
B.Tech CSE (Data Science & Analytics)
Interested in Data Science, Machine Learning, and Financial Analytics
