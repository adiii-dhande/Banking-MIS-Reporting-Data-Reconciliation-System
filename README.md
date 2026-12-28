# 🏦 Banking MIS Reporting & Data Reconciliation System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458?logo=pandas)
![SQL](https://img.shields.io/badge/SQL-Data%20Analytics-336791?logo=postgresql)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboards-F2C811?logo=powerbi)
![GitHub Actions](https://img.shields.io/github/actions/workflow/status/adiii-dhande/banking-mis-reconciliation/ci.yml?label=Data%20Pipeline&logo=githubactions)
![License](https://img.shields.io/badge/License-MIT-green)

**An end-to-end banking analytics solution for MIS reporting, transaction monitoring, data reconciliation, exception detection, and root cause analysis.**

[Overview](#-project-overview) •
[Architecture](#-system-architecture) •
[KPIs](#-business-kpis) •
[Dashboard](#-power-bi-dashboard) •
[Getting Started](#-getting-started)

</div>

---

## 📌 Project Overview

Banking operations generate large volumes of transaction data across multiple systems. Inconsistent records, duplicate transactions, failed payments, and delayed reporting can impact operational efficiency and decision-making.

This project simulates a banking MIS and reconciliation system that processes transaction data, validates records, identifies discrepancies, and generates business intelligence reports.

The solution combines **Python, Pandas, SQL, Power BI, and DAX** to transform raw banking data into reliable and actionable business insights.

> All banking data used in this project is synthetic and does not contain real customer information.

---

## 🎯 Business Problem

Manual banking reporting and reconciliation processes can lead to:

- Missing or duplicate transaction records.
- Incorrect financial reporting.
- Delayed identification of failed transactions.
- Inconsistent data between source and target systems.
- Limited visibility into operational KPIs.
- Time-consuming investigation of recurring exceptions.

## 💡 Proposed Solution

Build an automated analytics and reconciliation system that:

- Extracts and processes banking transaction data.
- Performs data cleaning and validation.
- Reconciles source and target records.
- Identifies operational exceptions.
- Supports root cause analysis.
- Generates interactive MIS dashboards.
- Produces Power BI-ready reporting datasets.

---

## 🏗️ System Architecture

```mermaid
flowchart TD

    A[Banking Transaction Data] --> B[Python ETL Pipeline]

    B --> C[Data Cleaning & Validation]

    C --> D[SQL Database]

    D --> E[Data Reconciliation Engine]

    E --> F[Exception Detection]

    F --> G[Root Cause Analysis]

    G --> H[Reporting Dataset]

    H --> I[Power BI Dashboard]

    I --> J[MIS & Operational Insights]
```

### Data Flow

| Layer | Technology | Responsibility |
|---|---|---|
| Data Source | CSV | Synthetic banking transactions |
| Extraction | Python | Data ingestion |
| Transformation | Pandas | Cleaning and standardization |
| Storage | PostgreSQL | Structured data storage |
| Validation | Python & SQL | Data quality checks |
| Reconciliation | SQL | Source-to-target comparison |
| Analysis | SQL & Python | Exception and root cause analysis |
| Reporting | Power BI & DAX | MIS dashboards and KPIs |

---

## 🛠️ Technology Stack

| Technology | Usage |
|---|---|
| Python | ETL and automation |
| Pandas | Data cleaning and transformation |
| PostgreSQL | Transaction storage and analytics |
| SQL | Reconciliation and KPI analysis |
| Power BI | Business intelligence dashboard |
| DAX | Business KPI calculations |
| Pytest | Data validation testing |
| GitHub Actions | Automated pipeline testing |

---

## 📂 Dataset Description

The project uses a synthetic banking transaction dataset representing common banking operations.

### Sample Transaction Schema

| Column | Description |
|---|---|
| `transaction_id` | Unique transaction identifier |
| `customer_id` | Anonymized customer identifier |
| `account_id` | Anonymized account identifier |
| `transaction_date` | Date of transaction |
| `transaction_amount` | Transaction value |
| `transaction_type` | Credit or debit |
| `payment_channel` | UPI, NEFT, IMPS or other channel |
| `transaction_status` | Success, failed or pending |
| `source_system` | Originating system |
| `failure_reason` | Reason for failed transaction |

---

## ⚙️ Core Features

<details>
<summary><b>1. Automated ETL Pipeline</b></summary>

- Extract transaction records from CSV files.
- Standardize column names and data types.
- Handle missing and invalid values.
- Transform raw records into structured datasets.
- Load validated data into PostgreSQL.
- Generate reporting-ready outputs.

</details>

<details>
<summary><b>2. Data Quality Validation</b></summary>

- Null value detection.
- Duplicate transaction identification.
- Invalid transaction amount checks.
- Schema validation.
- Date format validation.
- Transaction status consistency checks.

</details>

<details>
<summary><b>3. Data Reconciliation</b></summary>

The reconciliation module compares source and target datasets to identify:

- Missing transaction records.
- Duplicate transactions.
- Amount mismatches.
- Status inconsistencies.
- Source-to-target record count differences.

### Reconciliation Workflow

```mermaid
flowchart LR

    A[Source Records] --> C[Comparison Engine]

    B[Target Records] --> C

    C --> D{Records Match?}

    D -->|Yes| E[Validated Records]

    D -->|No| F[Exception Report]

    F --> G[Root Cause Analysis]
```

</details>

<details>
<summary><b>4. Root Cause Analysis</b></summary>

The system groups exceptions by failure category, transaction type, payment channel, and source system.

Example exception categories:

| Exception | Possible Root Cause |
|---|---|
| Missing record | Incomplete data ingestion |
| Duplicate transaction | Repeated source record |
| Amount mismatch | Transformation inconsistency |
| Failed transaction | Payment processing error |
| Invalid status | Incorrect source value |
| Schema mismatch | Unexpected source format |

These are simulated diagnostic categories, not real banking incident classifications.

</details>

<details>
<summary><b>5. MIS Reporting</b></summary>

- Daily transaction summaries.
- Transaction success and failure trends.
- Payment channel performance.
- Exception monitoring.
- Reconciliation summaries.
- Operational KPI reporting.

</details>

---

## 📊 Business KPIs

| KPI | Description |
|---|---|
| Total Transactions | Total processed transaction records |
| Total Transaction Value | Sum of transaction amounts |
| Successful Transactions | Successfully completed transactions |
| Failed Transactions | Transactions marked as failed |
| Success Rate | Successful transactions / total transactions |
| Failure Rate | Failed transactions / total transactions |
| Reconciliation Rate | Matched records / source records |
| Exception Count | Total identified discrepancies |
| Duplicate Count | Duplicate transaction records |
| Missing Record Count | Records absent from target data |

### Sample DAX Measures

```dax
Total Transactions =
COUNTROWS(Transactions)
```

```dax
Total Transaction Value =
SUM(Transactions[transaction_amount])
```

```dax
Successful Transactions =
CALCULATE(
    [Total Transactions],
    Transactions[transaction_status] = "Success"
)
```

```dax
Failed Transactions =
CALCULATE(
    [Total Transactions],
    Transactions[transaction_status] = "Failed"
)
```

```dax
Transaction Success Rate =
DIVIDE(
    [Successful Transactions],
    [Total Transactions],
    0
)
```

```dax
Transaction Failure Rate =
DIVIDE(
    [Failed Transactions],
    [Total Transactions],
    0
)
```

Format success and failure rates as percentages in Power BI.

---

## 📈 Power BI Dashboard

The proposed dashboard contains three analytical pages.

### Page 1 — Banking MIS Overview

- Total transactions
- Total transaction value
- Successful transactions
- Failed transactions
- Transaction success rate
- Monthly transaction trends
- Payment channel distribution

### Page 2 — Reconciliation & Data Quality

- Source record count
- Target record count
- Matched records
- Missing records
- Duplicate transactions
- Amount discrepancies
- Reconciliation rate

### Page 3 — Exception & RCA Analysis

- Exceptions by category
- Failure reasons
- Payment channel failure rates
- Source system discrepancies
- Recurring exception trends

### Dashboard Preview

> Add your actual Power BI screenshots below after building the dashboard.

```markdown
![MIS Dashboard](docs/dashboard/mis_overview.png)

![Reconciliation Dashboard](docs/dashboard/reconciliation.png)

![RCA Dashboard](docs/dashboard/rca_analysis.png)
```

---

## 🗄️ SQL Analytics

### Identify Duplicate Transactions

```sql
SELECT
    transaction_id,
    COUNT(*) AS occurrence_count
FROM transactions
GROUP BY transaction_id
HAVING COUNT(*) > 1;
```

### Calculate Payment Channel Performance

```sql
SELECT
    payment_channel,
    COUNT(*) AS total_transactions,
    SUM(
        CASE
            WHEN transaction_status = 'Success'
            THEN 1
            ELSE 0
        END
    ) AS successful_transactions,
    SUM(
        CASE
            WHEN transaction_status = 'Failed'
            THEN 1
            ELSE 0
        END
    ) AS failed_transactions
FROM transactions
GROUP BY payment_channel
ORDER BY total_transactions DESC;
```

### Identify Missing Target Records

```sql
SELECT
    s.transaction_id,
    s.transaction_amount,
    s.transaction_status
FROM source_transactions s
LEFT JOIN target_transactions t
    ON s.transaction_id = t.transaction_id
WHERE t.transaction_id IS NULL;
```

### Identify Amount Discrepancies

```sql
SELECT
    s.transaction_id,
    s.transaction_amount AS source_amount,
    t.transaction_amount AS target_amount,
    s.transaction_amount - t.transaction_amount
        AS amount_difference
FROM source_transactions s
INNER JOIN target_transactions t
    ON s.transaction_id = t.transaction_id
WHERE s.transaction_amount
    <> t.transaction_amount;
```

---

## 📁 Project Structure

```text
banking-mis-reconciliation/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── reconciliation/
│
├── src/
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   ├── validate.py
│   └── reconcile.py
│
├── sql/
│   ├── schema.sql
│   ├── reconciliation.sql
│   ├── data_quality.sql
│   └── kpi_analysis.sql
│
├── powerbi/
│   └── banking_mis_dashboard.pbix
│
├── tests/
│   ├── test_validation.py
│   └── test_reconciliation.py
│
├── docs/
│   ├── architecture/
│   └── dashboard/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── requirements.txt
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/adiii-dhande/banking-mis-reconciliation.git
```

```bash
cd banking-mis-reconciliation
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

On Linux or macOS:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Database

Create a `.env` file:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=banking_mis
DB_USER=your_username
DB_PASSWORD=your_password
```

### 5. Run the Pipeline

```bash
python src/extract.py
python src/transform.py
python src/validate.py
python src/load.py
python src/reconcile.py
```

### 6. Run Data Quality Tests

```bash
pytest -v
```

### 7. Open Power BI Dashboard

Open the dashboard file after creating it:

```text
powerbi/banking_mis_dashboard.pbix
```

---

## 🧪 Data Quality & Testing

| Test Category | Expected Result |
|---|---|
| Null Validation | Invalid records identified |
| Duplicate Detection | Duplicate transactions flagged |
| Schema Validation | Unexpected columns detected |
| Amount Validation | Invalid amounts identified |
| Reconciliation | Source and target discrepancies reported |
| Status Validation | Invalid transaction statuses detected |

---

## 📉 Business Impact

This project is designed to support:

- Reduced manual reconciliation effort.
- Faster identification of transaction exceptions.
- Improved reporting accuracy.
- Better visibility into banking operations.
- Automated data quality monitoring.
- Consistent and reliable MIS reporting.

Actual performance and improvement metrics will be documented after implementation and testing.

---

## 🔮 Future Improvements

- Incremental data processing.
- Automated exception alerts.
- Historical reconciliation tracking.
- Role-based dashboard access.
- Scheduled ETL execution.
- Advanced anomaly detection.
- Integration with cloud data warehouses.
- Automated daily MIS report generation.

---

## 👨‍💻 Author

**Aditya Dhande**

Data Analyst | SQL | Python | Power BI | Data Engineering
---

<div align="center">

**Built for learning and demonstrating Banking MIS, Business Intelligence, and Data Reconciliation workflows.**

⭐ Star this repository if you find it useful.

</div>
