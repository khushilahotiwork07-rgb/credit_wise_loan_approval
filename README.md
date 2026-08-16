# credit_wise_loan_approval

CreditWise Loan System

Machine learning project that predicts whether a loan application should be Approved or Rejected, based on an applicant's personal, financial, and credit information.

Problem Statement

SecureTrust Bank, a mid-sized financial company, offers personal and home loans across urban and rural India. Every day, hundreds of applications come in through online and branch channels.

Loan officers currently verify applications manually — checking income proof, employment details, and credit history by hand. This process is slow, inconsistent, and prone to two costly mistakes:

Good applicants get wrongly rejected, costing the bank business.
High-risk applicants get approved, leading to financial losses.
Objective

Build a machine learning model that learns patterns from historical loan applications and predicts loan approval outcomes accurately, quickly, and consistently — supporting (not replacing) the bank's final human verification step.

Dataset

Each row represents one loan applicant, with 1,000 records across 20 columns.

Column	Description
Applicant_ID	Unique applicant ID
Applicant_Income	Monthly income of applicant
Coapplicant_Income	Monthly income of co-applicant
Employment_Status	Salaried / Self-Employed / Business
Age	Applicant age
Marital_Status	Married / Single
Dependents	Number of dependents
Credit_Score	Credit bureau score
Existing_Loans	Number of already running loans
DTI_Ratio	Debt-to-income ratio
Savings	Savings balance
Collateral_Value	Value of collateral provided
Loan_Amount	Loan amount requested
Loan_Term	Loan duration (months)
Loan_Purpose	Home / Education / Personal / Business
Property_Area	Urban / Semi-Urban / Rural
Education_Level	Graduate / Postgraduate / Undergraduate
Gender	Male / Female
Employer_Category	Govt / Private / Self
Loan_Approved (Target)	1 = Approved, 0 = Rejected
Project Workflow
 Data understanding & exploration
 Exploratory Data Analysis (EDA)
 Data cleaning & handling missing values
 Feature engineering & encoding
 Train/test split
 Model building & comparison
 Model evaluation (accuracy, precision, recall, F1, ROC-AUC)
 Conclusions & possible next steps (e.g. deployment)
Tech Stack
Python
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn
Jupyter Lab
Project Status

🚧 In progress — dataset loaded, EDA and modeling underway.

Repository Structure
creditwise-loan-approval-prediction/
├── data/
│   └── loan_approval_data.csv
├── notebooks/
│   └── credit_wise.ipynb
├── README.md
└── .gitignore
How to Run
bash
git clone https://github.com/khushilahotiwork07-rgb/creditwise-loan-approval-prediction.git
cd creditwise-loan-approval-prediction
jupyter lab

Open notebooks/credit_wise.ipynb and run the cells in order.

Author

Khushi Lahoti B.Tech AIML student GitHub: @khushilahotiwork07-rgb
