# Customer Churn Prediction – Telecom Company

> **Project 1 | Machine Learning Classification**  
> Predict customer churn and provide data-driven retention strategies for a telecom company.

---

## Problem Statement

A telecom company is experiencing a high rate of customer churn, leading to significant revenue loss. The company aims to identify the key factors influencing churn and build a predictive model to proactively support customer retention.

---

## Objectives

1. Identify key features contributing to customer churn.
2. Build a machine learning model to predict customer churn with **≥ 85% accuracy**.
3. Provide actionable recommendations to reduce churn by **15%**.

---

## Project Structure

```
DATA_SCIENCE_PROJECT/
│
├── data/
│   └── telco_churn.xlsx              # Raw dataset (Telco customer data)
│
├── models/                           # Saved model artefacts
│
├── notebooks/
│   └── notebooks/
│       ├── 01_Customer_Churn_Analysis.ipynb       # Initial analysis notebook
│       ├── 02_data_understanding.ipynb            # Data exploration notebook
│       └── 03_Customer_Churn_Complete_Project.ipynb  # Full end-to-end project notebook
│
├── .venv/                            # Python virtual environment
├── README.md                         # Project documentation
```

---

## Dataset

| Property | Detail |
|---|---|
| **File** | `data/telco_churn.xlsx` |
| **Source** | Telco Customer Churn (IBM Sample Dataset) |
| **Records** | ~7,043 customers |
| **Target Column** | `Churn Label` (Yes / No) |
| **Features** | Demographics, account info, service subscriptions, charges |

### Key Columns

| Column | Description |
|---|---|
| `Tenure Months` | How long the customer has been with the company |
| `Monthly Charges` | Monthly bill amount |
| `Total Charges` | Total bill since joining |
| `Contract` | Month-to-month, One year, Two year |
| `Internet Service` | DSL, Fiber optic, No |
| `Payment Method` | Electronic check, Mailed check, Bank transfer, Credit card |
| `Churn Label` | **Target** – Yes (churned) / No (retained) |

---

## Methodology

### 1. Exploratory Data Analysis (EDA)
- Churn distribution (count + percentage)
- Churn by contract type, internet service, payment method
- Monthly charges and tenure boxplots by churn status

### 2. Data Preprocessing
- Dropped irrelevant columns: `CustomerID`, `Country`, `State`, `City`, `Zip Code`, `Lat Long`, `Churn Reason`, `Churn Score`
- Converted `Total Charges` from object to numeric; filled missing values with median
- Encoded target: `Yes → 1`, `No → 0`

### 3. Feature Engineering
- One-hot encoding of all categorical variables (`pd.get_dummies`, `drop_first=True`)
- Removed `Churn Value` to prevent data leakage

### 4. Modelling
| Model | Description |
|---|---|
| **Logistic Regression** | Baseline model with `StandardScaler` pipeline |
| **Random Forest** | 800 estimators, max depth 20 – advanced model |

### 5. Evaluation
- Accuracy, Precision, Recall, F1-Score, ROC-AUC
- Confusion matrices and overlaid ROC curves

---

## Results

| Model | Accuracy | ROC-AUC |
|---|---|---|
| Logistic Regression | ~80% | ~84% |
| **Random Forest** | **~85%+** | **~92%+** |

✅ The **Random Forest model meets the ≥ 85% accuracy goal**.

---

## Top 3 Churn Drivers

| Rank | Factor | Insight |
|---|---|---|
| 🥇 1 | **Fiber Optic Internet Service** | Highest churn predictor – customers expect premium service quality matching the premium price |
| 🥈 2 | **Month-to-Month Contract** | No switching cost; customers can leave at any dissatisfaction point |
| 🥉 3 | **High Monthly / Total Charges** | Price-sensitive customers churn when they perceive better value elsewhere |

---

## Retention Recommendations

| Priority | Strategy | Target Segment |
|---|---|---|
| 🔴 High | Loyalty discounts (10–15% bill credit after 6 months) for fiber optic customers | Fiber optic, < 12 months tenure |
| 🔴 High | Contract migration incentives (waive a month's fee, device upgrades) to shift month-to-month customers to annual | All month-to-month customers |
| 🟠 Medium | Flexible service bundling / personalised pricing for high-charge customers | Monthly Charges > $70 |
| 🟠 Medium | Early engagement programme – check-in calls at 30/60/90 days | New customers (tenure < 6 months) |
| 🟡 Low | Deploy churn prediction model in production to trigger automated retention offers | Model-flagged at-risk customers |
| 🟡 Low | Improve fiber optic SLA and service reliability | All fiber optic subscribers |

---

## Setup & Usage

### Prerequisites
- Python 3.9+
- Virtual environment (`.venv` included)

### Install Dependencies

```bash
# Activate virtual environment (Windows)
.venv\Scripts\activate

# Install required packages
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

### Run the Notebook

```bash
jupyter notebook notebooks/notebooks/03_Customer_Churn_Complete_Project.ipynb
```

Or open directly in **VS Code** with the Jupyter extension.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.x | Core language |
| pandas / numpy | Data manipulation |
| matplotlib / seaborn | Visualisation |
| scikit-learn | ML modelling & evaluation |
| Jupyter Notebook | Interactive analysis |
| openpyxl | Excel file reading |

---

## Author

**Sanket**  
Data Science Project – March 2026
