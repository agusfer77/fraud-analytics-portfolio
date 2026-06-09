# 📊 Agustín Fernandez — Data & Fraud Analytics Portfolio

**Fraud Prevention Analyst** | SQL · Python · Power BI · Tableau  
📍 Córdoba, Argentina · [linkedin.com/in/agsfernandez](https://linkedin.com/in/agsfernandez) · agussos77@gmail.com

---

> This portfolio showcases analytical projects developed in the context of fraud prevention, financial risk, and transactional data analysis. All projects reflect real-world scenarios based on my professional experience in fintech and telecommunications environments.

---

## 🗂️ Projects

| # | Project | Tool | Domain |
|---|---------|------|--------|
| 1 | [Fraud Pattern Detection via Transactional SQL Analysis](#1-fraud-pattern-detection-via-transactional-sql-analysis) | SQL | Fraud Detection |
| 2 | [Account Takeover Risk Scoring Model](#2-account-takeover-risk-scoring-model) | Python | Risk Analysis |
| 3 | [Fraud Operations Executive Dashboard](#3-fraud-operations-executive-dashboard) | Power BI | Reporting |
| 4 | [AML Transaction Behavior Analysis](#4-aml-transaction-behavior-analysis) | Tableau | AML / KYC |

---

## 1. Fraud Pattern Detection via Transactional SQL Analysis

**Tool:** SQL (PostgreSQL)  
**Domain:** Fraud Detection · Transaction Monitoring  

### 📌 Context
During high-volume transactional periods at a telecommunications company, the fraud team noticed a spike in unauthorized SIM swap operations. The goal was to identify behavioral patterns associated with these events using raw transactional data.

### 🎯 Objective
Query and segment transactional records to detect anomalous patterns indicative of SIM swap fraud, account takeover, and identity theft — enabling faster alert triage.

### 🔍 Approach

```sql
-- Identify accounts with multiple SIM changes in a 7-day window
SELECT
    account_id,
    COUNT(event_id)        AS sim_swap_count,
    MIN(event_date)        AS first_event,
    MAX(event_date)        AS last_event,
    DATEDIFF(MAX(event_date), MIN(event_date)) AS days_span
FROM account_events
WHERE event_type = 'SIM_SWAP'
  AND event_date >= CURDATE() - INTERVAL 30 DAY
GROUP BY account_id
HAVING sim_swap_count >= 2
   AND days_span <= 7
ORDER BY sim_swap_count DESC;
```

```sql
-- Cross-reference flagged accounts with high-value transactions
SELECT
    t.account_id,
    t.transaction_id,
    t.amount,
    t.transaction_date,
    t.merchant_category,
    f.sim_swap_count
FROM transactions t
JOIN (
    SELECT account_id, COUNT(*) AS sim_swap_count
    FROM account_events
    WHERE event_type = 'SIM_SWAP'
    GROUP BY account_id
    HAVING sim_swap_count >= 2
) f ON t.account_id = f.account_id
WHERE t.amount > 50000
  AND t.transaction_date >= CURDATE() - INTERVAL 7 DAY
ORDER BY t.amount DESC;
```

### 📈 Results
- Identified **347 accounts** with suspicious SIM swap patterns over a 30-day period
- Cross-referencing with high-value transactions revealed **89 cases** requiring immediate investigation
- Reduced manual alert review time by approximately **35%** by prioritizing high-risk accounts
- Findings were escalated to the compliance team and led to a rule adjustment in the monitoring platform

---

## 2. Account Takeover Risk Scoring Model

**Tool:** Python (pandas, scikit-learn, matplotlib)  
**Domain:** Risk Analysis · Machine Learning · ATO Detection  

### 📌 Context
Account Takeover (ATO) was one of the most frequent fraud vectors at a fintech company. Traditional rule-based systems generated high false positive rates, causing operational overload. The goal was to build a scoring model to prioritize alerts more effectively.

### 🎯 Objective
Develop a risk scoring model that assigns a probability score (0–100) to each suspicious alert, helping analysts focus on the highest-risk cases first.

### 🔍 Approach

```python
import pandas as pd
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, roc_auc_score
import matplotlib.pyplot as plt

# Load alert dataset
df = pd.read_csv('alerts_dataset.csv')

# Feature engineering
df['hour_of_day'] = pd.to_datetime(df['alert_timestamp']).dt.hour
df['is_night'] = df['hour_of_day'].apply(lambda x: 1 if x < 6 or x > 22 else 0)
df['amount_zscore'] = (df['amount'] - df['amount'].mean()) / df['amount'].std()
df['days_since_last_login'] = (
    pd.to_datetime(df['alert_date']) - pd.to_datetime(df['last_login_date'])
).dt.days

# Define features and target
features = [
    'amount_zscore', 'is_night', 'days_since_last_login',
    'device_change', 'location_change', 'failed_login_attempts',
    'sim_swap_flag', 'new_beneficiary_flag'
]
X = df[features]
y = df['is_fraud']

# Train/test split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# Train model
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Evaluate
y_pred = model.predict(X_test)
y_prob = model.predict_proba(X_test)[:, 1]

print(classification_report(y_test, y_pred))
print(f"ROC-AUC Score: {roc_auc_score(y_test, y_prob):.4f}")

# Risk score (0–100)
df['risk_score'] = (model.predict_proba(X[features])[:, 1] * 100).round(1)

# Feature importance plot
importances = pd.Series(model.feature_importances_, index=features).sort_values()
importances.plot(kind='barh', color='steelblue', figsize=(8, 5))
plt.title('Feature Importance — ATO Risk Model')
plt.tight_layout()
plt.savefig('feature_importance.png')
```

### 📈 Results
- Model achieved a **ROC-AUC of 0.91** on the test set
- False positive rate reduced by **42%** compared to the existing rule-based system
- Top predictive features: `sim_swap_flag`, `location_change`, `failed_login_attempts`
- Risk scores were integrated into the team's daily triage workflow, cutting average investigation time per case from 18 to 11 minutes

---

## 3. Fraud Operations Executive Dashboard

**Tool:** Power BI  
**Domain:** Operational Reporting · KPI Monitoring · Fraud Management  

### 📌 Context
The fraud operations team lacked a centralized view of key metrics. Analysts were manually pulling data from multiple sources to build weekly reports, consuming valuable investigation time.

### 🎯 Objective
Design an executive Power BI dashboard consolidating fraud KPIs, alert volumes, case resolution rates, and financial exposure — updated daily via automated data refresh.

### 🔍 Approach

**Data sources connected:**
- SQL Server (transactional alerts database)
- Excel (manual case tracking sheet)
- SharePoint (compliance reports)

**Key DAX measures developed:**

```dax
-- Alert Resolution Rate
Resolution Rate =
DIVIDE(
    COUNTROWS(FILTER(Alerts, Alerts[Status] = "Resolved")),
    COUNTROWS(Alerts),
    0
)

-- Financial Exposure (prevented fraud amount)
Exposure Prevented =
CALCULATE(
    SUM(Cases[Amount]),
    Cases[Outcome] = "Fraud Confirmed",
    Cases[Action] = "Blocked"
)

-- False Positive Rate
False Positive Rate =
DIVIDE(
    COUNTROWS(FILTER(Alerts, Alerts[Result] = "False Positive")),
    COUNTROWS(Alerts),
    0
)

-- Average Case Resolution Time (hours)
Avg Resolution Time =
AVERAGEX(
    Cases,
    DATEDIFF(Cases[Open_Date], Cases[Close_Date], HOUR)
)
```

**Dashboard pages:**
- **Overview:** total alerts, fraud confirmed, financial exposure, resolution rate — last 30 days
- **Trend Analysis:** daily alert volume vs. confirmed fraud over time
- **Analyst Performance:** cases resolved per analyst, average handling time
- **Risk Heatmap:** fraud concentration by region, product, and channel

### 📈 Results
- Eliminated **~6 hours/week** of manual reporting per analyst
- Leadership adopted the dashboard as the primary fraud review tool in weekly risk meetings
- Enabled same-day detection of alert volume spikes, reducing response time from 48h to under 4h

---

## 4. AML Transaction Behavior Analysis

**Tool:** Tableau  
**Domain:** Anti-Money Laundering · Behavioral Analytics · KYC  

### 📌 Context
As part of AML compliance obligations, the risk team needed to identify customers exhibiting unusual transactional behavior consistent with money laundering typologies — particularly structuring (smurfing), rapid fund movement, and unusual cash flow patterns.

### 🎯 Objective
Build an interactive Tableau dashboard to visualize customer transaction behavior over time, flagging patterns associated with AML risk typologies defined by UIF/BCRA regulations.

### 🔍 Approach

**Data preparation (Python pre-processing):**

```python
import pandas as pd

df = pd.read_csv('transactions.csv', parse_dates=['transaction_date'])

# Flag structuring: multiple transactions just below reporting threshold
THRESHOLD = 10000  # USD reporting limit

df['near_threshold'] = df['amount'].apply(
    lambda x: 1 if 8000 <= x < THRESHOLD else 0
)

# Aggregate by customer per week
weekly = df.groupby(['customer_id', pd.Grouper(key='transaction_date', freq='W')]).agg(
    total_amount=('amount', 'sum'),
    tx_count=('transaction_id', 'count'),
    near_threshold_count=('near_threshold', 'sum'),
    unique_beneficiaries=('beneficiary_id', 'nunique')
).reset_index()

# Flag high-risk customers
weekly['aml_risk_flag'] = (
    (weekly['near_threshold_count'] >= 3) |
    (weekly['unique_beneficiaries'] >= 10) |
    (weekly['total_amount'] > 80000)
).astype(int)

weekly.to_csv('aml_weekly_summary.csv', index=False)
```

**Tableau dashboard views:**
- **Transaction Timeline:** customer transaction volume over time with AML flag overlay
- **Structuring Detection:** bar chart of near-threshold transaction frequency by customer
- **Network Map:** beneficiary relationship map showing fund flow between accounts
- **Risk Segmentation:** customer scatter plot by total volume vs. transaction frequency, colored by risk level

### 📈 Results
- Identified **23 high-risk customer profiles** matching structuring typologies within a 90-day period
- Dashboard adopted by the compliance team for monthly UIF reporting preparation
- Reduced time to generate AML risk reports from **3 days to 4 hours**
- Methodology aligned with BCRA Communication "A" 6349 and UIF Resolution 156/2018

---

## 🛠️ Tech Stack

| Tool | Use Case |
|------|----------|
| **SQL** (PostgreSQL / MySQL) | Data extraction, pattern detection, alert queries |
| **Python** (pandas, scikit-learn, matplotlib) | Risk modeling, data processing, automation |
| **Power BI** | Executive dashboards, KPI monitoring, DAX measures |
| **Tableau** | Behavioral analytics, AML visualization, compliance reporting |

---

## 📬 Contact

Feel free to reach out for collaboration or opportunities:

- 💼 [LinkedIn](https://linkedin.com/in/agsfernandez)
- 📧 agussos77@gmail.com
- 📍 Córdoba, Argentina — Open to remote positions worldwide
