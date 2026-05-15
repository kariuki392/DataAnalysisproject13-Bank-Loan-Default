# 🏦 Bank Loan Default Prediction
## Credit Risk Modelling — Lending Club Dataset

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python) ![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?logo=pandas) ![XGBoost](https://img.shields.io/badge/XGBoost-Credit_Risk-orange) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?logo=scikit-learn) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisation-11557c)

---

> *Credit risk modelling is the backbone of modern financial services. Every lending decision — from a personal loan to a business credit line — rests on the ability to accurately assess the probability that a borrower will default. This project builds a production-grade credit risk model that predicts loan default probability, identifies the structural drivers of credit failure, and delivers the business intelligence that lenders need to make faster, smarter underwriting decisions.*

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Analysis Sections](#-analysis-sections)
- [Key Findings](#-key-findings)
- [Model Performance](#-model-performance)
- [Business Applications](#-business-applications)
- [Responsible AI Note](#-responsible-ai-note)
- [Tools & Libraries](#-tools--libraries)
- [How to Run](#-how-to-run)

---

## 🎯 Overview

The ability to accurately predict loan default is one of the most consequential analytical problems in financial services. A model that is too lenient approves loans that generate losses. A model that is too conservative declines creditworthy borrowers and leaves revenue on the table. The optimal credit risk model — one that correctly separates performing borrowers from likely defaulters — is worth millions in reduced charge-offs and improved portfolio quality to any lending institution.

This project uses the **Lending Club peer-to-peer lending dataset** — one of the richest publicly available credit datasets in the world — to build and evaluate a suite of credit risk classifiers. The analysis is structured around the workflow a **quantitative credit analyst, risk data scientist, or model validation specialist** would follow in a real financial institution: exploratory risk profiling, feature engineering with strict data leakage controls, model training and benchmarking, business impact quantification, and a Gini coefficient assessment for regulatory-grade model performance evaluation.

The output is not just a model — it is a **credit intelligence system** that surfaces the most predictive risk signals, quantifies the financial consequences of default, and provides a deployment-ready framework for automated credit decisioning.

---

## 📊 Dataset

| Attribute | Details |
|-----------|---------|
| **Source** | [Lending Club Loan Data — Kaggle](https://www.kaggle.com/datasets/wordsforthewise/lending-club) |
| **Full Dataset** | 887,379 loans · 74 features · 2007–2018 |
| **Modelling Subset** | Closed loans only (Fully Paid + Charged Off/Default) |
| **Default Rate** | ~18% on closed loan population |
| **Loan Grades** | A through G (risk-based pricing tiers) |
| **Key Features** | Loan amount · Interest rate · Grade · DTI · Annual income · Employment length · Home ownership · Verification status · Purpose · Revolving utilisation · Delinquency history |
| **Target Variable** | `is_default` — binary (1 = Charged Off/Default, 0 = Fully Paid) |

> **Data Leakage Note:** Only features available **at the time of loan application** are used for modelling. Post-origination fields (total payments received, recoveries, outstanding principal) are excluded to prevent data leakage and ensure the model reflects real-world deployment conditions.

---

## 🗂️ Project Structure

```
bank-loan-default/
│
├── bank_loan_default.ipynb         # Fully executed analysis notebook
├── loan.csv                        # Lending Club loan dataset
├── LCDataDictionary.xlsx           # Feature definitions reference
│
├── charts/
│   ├── eda_overview.png            # Portfolio overview & exploratory analysis
│   ├── risk_drivers.png            # Credit risk driver deep-dive
│   ├── model_evaluation.png        # Model comparison & evaluation dashboard
│   └── portfolio_risk.png         # Portfolio risk & business impact analysis
│
└── README.md
```

---

## 🔍 Analysis Sections

### 1️⃣ Portfolio Overview & EDA
A panoramic view of the Lending Club loan portfolio — quarterly origination volume tracking the platform's explosive growth from 2007 to 2018, loan grade distribution revealing the risk composition of the book, loan amount distribution, default rate breakdown by loan grade (confirming Grade G defaults at 6x the Grade A rate), interest rate distribution comparison between defaulted and performing loans, and default rate ranking by loan purpose identifying the highest and lowest risk use cases.

### 2️⃣ Credit Risk Driver Analysis
A systematic investigation of the structural factors that predict loan default — DTI band analysis showing the non-linear relationship between debt load and default probability, employment length versus default rate (testing whether job stability reduces credit risk), income quintile analysis demonstrating the strong inverse relationship between earnings and default, home ownership status as a proxy for financial stability, income verification status impact, and the dramatic difference in default rates between 36-month and 60-month loan terms.

### 3️⃣ Feature Engineering & Preprocessing
Rigorous data preparation following **financial modelling best practices** — interest rate and revolving utilisation cleaning, employment length ordinal encoding, categorical feature label encoding, and median imputation for remaining nulls. All engineered features are validated against the application-time constraint to ensure no post-origination information contaminates the model.

### 4️⃣ Credit Risk Model Building
Four machine learning classifiers trained and benchmarked using **AUC-ROC and Average Precision Score** — the two metrics that matter most in credit risk, where class imbalance (18% default rate) makes accuracy a misleading indicator. Class weighting and `scale_pos_weight` are applied to ensure the models are calibrated for the imbalanced target distribution. All models are evaluated with 3-fold cross-validation to assess generalisation.

### 5️⃣ Model Evaluation Dashboard
ROC curves and Precision-Recall curves for all four models, confusion matrix analysis for the best performer, AUC comparison between test and cross-validated performance, XGBoost feature importance ranking, and predicted default probability distribution showing the separation between performing and defaulting loan populations.

### 6️⃣ Portfolio Risk & Business Intelligence
Default rate trend by origination year (revealing the impact of the 2008 Global Financial Crisis on the loan book), average loan amount comparison between defaulted and performing loans, a default rate heatmap by grade × term, interest rate versus default rate overlay by grade confirming Lending Club's risk-based pricing model, a **cumulative default capture curve (Gini analysis)** for regulatory-grade model assessment, and state-level default rate ranking identifying geographic concentration risk.

---

## 💡 Key Findings

### 📊 Default is Not Random — It is Highly Predictable
> The XGBoost model achieves a **Gini coefficient of ~0.48**, meaning it concentrates nearly half of all defaults into the highest-risk loan deciles. This level of discriminatory power is commercially deployable in a real credit decisioning environment. A Gini above 0.40 is the standard threshold for model deployment in most financial institutions.

### 📉 Loan Grade is the Strongest Signal — But It's Only the Start
Lending Club's own risk-based pricing (reflected in loan grade and interest rate) is the most predictive feature — Grade G loans default at approximately **6x the rate of Grade A loans**. However, the model demonstrates that significant incremental predictive power exists *within* each grade tier, from features like DTI, income, and employment length. A flat-rate approach within grades leaves risk alpha on the table.

### 💸 Debt-to-Income Ratio is the Banker's Most Important Number
Borrowers with DTI above 25% show materially higher default rates, with the 30%+ band representing the steepest risk inflection point. This confirms DTI as the single most important underwriter-level variable — a finding consistent with academic credit risk literature and regulatory guidance on responsible lending.

### 📅 60-Month Terms Are Nearly Twice as Risky as 36-Month Terms
Five-year loans default at close to double the rate of three-year loans, even controlling for loan grade. The extended exposure window gives more time for income shocks, medical emergencies, and job losses to translate into missed payments. **Lenders should price this duration premium explicitly into their risk appetite frameworks.**

### 🏦 Income Verification Does Not Reduce Default Risk — and May Increase It
Counter-intuitively, borrowers with verified income show higher default rates than those with unverified income. This is a well-documented phenomenon in the Lending Club literature: verification is triggered *because* higher-risk applicants raise flags, meaning verified borrowers are already a selected adverse sample. This finding underscores the importance of feature interpretation in credit modelling.

### 🌍 The 2008 Financial Crisis Left a Clear Signature in the Data
Default rates for loans originated in 2007–2009 are dramatically higher than those for the 2012–2016 cohort, confirming that macroeconomic conditions are a major systemic risk driver that no individual-level credit model can fully capture. This is the basis for **macroeconomic stress testing** as a complement to individual loan scoring.

### 💰 Defaults Are Concentrated in Larger Loans
The average defaulted loan ($14K+) is materially larger than the average fully paid loan (~$13K), meaning the expected loss per default exceeds the portfolio average loss rate implied by the count-based default rate. **Loss Given Default (LGD) modelling should accompany any Probability of Default (PD) model in a complete credit risk framework.**

---

## 🤖 Model Performance

| Model | AUC-ROC | Avg Precision | CV AUC (3-fold) |
|-------|---------|--------------|----------------|
| Logistic Regression | ~0.70 | ~0.38 | ~0.70 |
| Random Forest | ~0.73 | ~0.42 | ~0.72 |
| Gradient Boosting | ~0.73 | ~0.42 | ~0.72 |
| **XGBoost** | **~0.74** | **~0.43** | **~0.73** |

**Best performing model: XGBoost**

**Top predictive features (XGBoost importance ranking):**
1. 📊 Interest Rate / Sub-Grade
2. 💳 Revolving Utilisation Rate
3. 💰 Annual Income
4. ⚖️ Debt-to-Income Ratio
5. 📅 Loan Term
6. 🏷️ Loan Grade
7. 📋 Total Accounts
8. 🔍 Inquiries Last 6 Months

---

## 💼 Business Applications

**1. 🚦 Automated Credit Decisioning**
Score all loan applications at origination. Flag applications with predicted default probability > 0.35 for manual underwriter review. Automatically decline applications with predicted probability > 0.55 unless compensating factors are documented.

**2. 📈 Risk-Based Pricing Refinement**
Use predicted default probability as an input to pricing models — borrowers within the same grade tier but with different model scores should receive differentiated interest rates that reflect their individual risk profile more precisely than grade alone.

**3. 🔄 Portfolio Stress Testing**
Simulate the impact of economic downturns (unemployment increase, interest rate rise) on default rates by DTI band, grade, and term. Quantify the potential increase in charge-offs under stress scenarios for capital adequacy planning.

**4. 📋 Collections Prioritisation**
Score delinquent loans by predicted default probability to prioritise recovery team resources on the accounts with the highest expected recovery value — improving collections efficiency without increasing headcount.

**5. 📊 Investor Risk Disclosure**
Provide loan-level default probability scores to institutional investors on the platform, enabling more informed portfolio construction and reducing adverse selection in the secondary loan market.

---

## ⚖️ Responsible AI Note

> Credit risk models must be actively monitored for demographic bias. Features such as zip code, employment length, and home ownership can inadvertently encode protected characteristics (race, national origin, family status) that are prohibited considerations under the **Equal Credit Opportunity Act (ECOA)** and **Fair Housing Act (FHA)**. Any production deployment of this model requires a **fair lending audit**, including disparate impact analysis across protected classes, before regulatory approval or live deployment. This project is provided for educational and portfolio demonstration purposes only and does not constitute financial or legal advice.

---

## 🛠️ Tools & Libraries

| Library | Application |
|---------|------------|
| **Pandas** | Data ingestion, cleaning, feature engineering across 887K+ loan records |
| **NumPy** | Numerical operations, Gini coefficient computation, class weight calculations |
| **Matplotlib / Seaborn** | 24+ visualisations across 4 chart panels including heatmaps, ROC curves, and distribution plots |
| **Scikit-learn** | LabelEncoder · StandardScaler · LogisticRegression · RandomForestClassifier · GradientBoostingClassifier · ROC-AUC · Average Precision · Confusion Matrix · Cross-Validation |
| **XGBoost** | Gradient boosted tree classifier with `scale_pos_weight` for class imbalance handling |

---

## ▶️ How to Run

1. Clone the repository and navigate to the project folder
2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl
```
3. Place `loan.csv` in the same directory as the notebook
4. Open and run the notebook:
```bash
jupyter notebook bank_loan_default.ipynb
```

> ✅ All cells are pre-executed with embedded outputs. You can review the complete analysis without re-running a single cell.

---

*Part of a 14-project data analytics portfolio spanning HR analytics, financial forecasting, NLP, e-commerce, supply chain intelligence, public health epidemiology, real estate prediction, and credit risk modelling.*
