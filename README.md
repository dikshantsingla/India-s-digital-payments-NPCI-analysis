# 🇮🇳 India's Digital Payments Landscape: NPCI Data Analysis (2021–2026)

### 📊 Exploring India's Digital Payments Ecosystem Through Financial Data Analytics

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-4c72b0)
![Industry](https://img.shields.io/badge/Industry-FinTech%20%7C%20Banking-green)
![Status](https://img.shields.io/badge/Status-Academic%20Project-success)

---

## 📌 Project Overview

India's digital payments ecosystem has experienced significant transformation through the expansion of Unified Payments Interface (UPI), electronic fund transfers, and other payment infrastructure.

This project analyses daily payment statistics associated with the **National Payments Corporation of India (NPCI)** to understand transaction activity, payment channel performance, growth patterns, and emerging trends across India's digital and electronic payment landscape.

Using Python-based financial data analytics, the project transforms raw payment statistics into meaningful visual insights and business recommendations relevant to banks, financial institutions, payment service providers, and FinTech businesses.

**Project Domain:** Financial Analytics | FinTech | Digital Banking | Payments Intelligence

**Academic Context:** MBA – Applied Finance | Generative AI & Data Analytics

**Analysis Period:** 2021–2026 (subject to dataset availability and completeness).

---

## 🎯 Project Objectives

- Analyse transaction volumes and reported transaction values across payment channels.
- Evaluate the growth and development of UPI transactions.
- Calculate Average Ticket Size (ATS) across different payment channels.
- Compare payment channel contributions by transaction value and volume.
- Identify monthly, weekday, and seasonal transaction patterns.
- Examine transaction volatility and unusual observations.
- Assess data quality through missing-value, duplicate, and outlier checks.
- Translate analytical findings into practical banking and FinTech business recommendations.

---

## 📂 Payment Channels Covered

The notebook dynamically identifies payment channels from the supplied NPCI dataset.

The analysis includes channels such as:

- UPI (Unified Payments Interface)
- IMPS (Immediate Payment Service)
- NEFT (National Electronic Funds Transfer)
- RTGS (Real Time Gross Settlement)
- AePS (Aadhaar Enabled Payment System)
- NACH (National Automated Clearing House)
- APBS (Aadhaar Payment Bridge System)
- FASTag (NETC)
- ATM Network (NFS)
- Cheque Truncation System (CTS)

*The actual channels analysed depend on the columns available in the uploaded dataset.*

---

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming and analysis |
| Google Colab | Cloud-based notebook execution |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analytical workflow |

---

## 📊 Analytical Methodology

### 1. Data Collection and Preparation
- Import daily NPCI payment statistics.
- Inspect dataset dimensions, columns, and data types.
- Identify payment channel transaction value and count fields.
- Convert date and numerical fields into appropriate formats.

### 2. Data Quality Assessment
- Identify missing observations.
- Check duplicate records and dates.
- Detect invalid dates and negative values.
- Flag unusual observations for further investigation.
- Preserve missing values rather than automatically replacing them with zero.

### 3. Exploratory Data Analysis (EDA)
- Calculate total transaction value.
- Calculate total transaction volume.
- Compare payment channel contributions.
- Calculate Average Ticket Size (ATS).
- Analyse year-on-year growth.
- Examine monthly and weekday transaction patterns.

### 4. Statistical Analysis
- Interquartile Range (IQR) outlier screening.
- Coefficient of Variation (CV) for relative volatility.
- Correlation analysis.
- Missing-value impact assessment.
- Reconciliation checks for calculated channel totals.

### 5. Data Visualization
The notebook includes visual analysis of:
- Payment channel performance.
- Transaction value and volume comparisons.
- UPI transaction growth.
- Average ticket size.
- Monthly transaction trends.
- Weekday patterns.
- Payment channel contribution.
- UPI monthly transaction heatmaps.

---

## 📈 Key Financial Metrics

| Metric | Description |
|---|---|
| Total Transaction Value | Aggregate reported payment value |
| Transaction Volume | Total number of reported transactions |
| Average Ticket Size (ATS) | Average reported value per transaction |
| Year-on-Year Growth | Percentage change between comparable periods |
| Compound Annual Growth Rate (CAGR) | Annualized growth over a defined period |
| Coefficient of Variation | Relative measure of transaction variability |
| Channel Contribution | Share of total reported value or volume |

**Average Ticket Size Formula:**

ATS = Total Transaction Value / Total Transaction Count

**CAGR Formula:**

CAGR = (Ending Value / Beginning Value)^(1 / Number of Years) - 1

---

## 💡 Business Applications and Strategic Insights

The analysis can support decision-making in the following areas:

**1. Digital Payment Strategy**
Understand the relative scale and growth of different payment channels to support digital banking strategies.

**2. Payment Infrastructure Planning**
Use observed transaction activity to inform infrastructure capacity, operational planning, and service reliability monitoring.

**3. Merchant Banking Opportunities**
Explore potential opportunities in merchant reconciliation, settlement reporting, payment analytics, and related financial services.

**4. Financial Inclusion**
Examine the activity of assisted payment channels such as AePS and ATM networks as a starting point for further financial inclusion research.

**5. Operational Risk Monitoring**
Identify unusual transaction observations and missing data periods that require verification.

**6. Business Intelligence**
Convert payment statistics into structured insights that can support banking and FinTech management decisions.

---

## 🚀 How to Run This Project

### Option 1: Google Colab (Recommended)

1. Download or clone this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload Notebook**.
4. Upload `NPCI_Group_Google_Colab_Analysis_Graphs_Fixed.ipynb`.
5. Run the notebook cells sequentially.
6. Upload the original NPCI CSV dataset when prompted.
7. Review the generated tables, statistical outputs, and visualizations.

### Option 2: Local Jupyter Environment

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/india-digital-payments-npci-analysis.git
```

Navigate into the project:

```bash
cd india-digital-payments-npci-analysis
```

Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Launch Jupyter:

```bash
jupyter notebook
```

Open the notebook and upload the required NPCI CSV dataset when prompted.

---

## 📁 Project Structure

```text
india-digital-payments-npci-analysis/
│
├── NPCI_Group_Google_Colab_Analysis_Graphs_Fixed.ipynb
│
├── data/
│   └── README.md
│
├── visualizations/
│   └── README.md
│
├── requirements.txt
│
├── README.md
│
└── LICENSE
```

*The data and visualization folders are suggested organizational structures and can be populated with the corresponding files.*

---

## ⚠️ Data Scope and Limitations

This project focuses on descriptive and exploratory analysis of reported NPCI payment activity.

The supplied dataset does not contain:

- Bank-level revenue or transaction fees.
- Operating costs or profit margins.
- Individual customer identities or behaviour.
- Confirmed fraud outcomes.
- Settlement balances or actual bank liquidity positions.

Consequently, the analysis cannot independently establish payment channel profitability, fraud incidence, customer behaviour, or actual bank liquidity.

Unusual observations are treated as review flags rather than confirmed errors.

Missing observations are not automatically interpreted as zero.

Any business recommendations should be evaluated alongside additional operational, financial, and regulatory information.

---

## 🎓 Project Context

Developed as a group academic project under:

**MBA – Applied Finance | Generative AI & Data Analytics**

The project demonstrates the practical application of Python, financial analytics, exploratory data analysis, statistical methods, and business interpretation to India's digital payments ecosystem.

---

## 👨‍💻 Author & Contributions

**Project:** India's Digital Payments Landscape – NPCI Data Analysis

**Focus Areas:** Financial Analytics | Python | Data Visualization | FinTech | Digital Payments

Contributions, suggestions, and constructive feedback are welcome.

---

## ⭐ Support

If you find this project useful for understanding India's digital payments ecosystem or financial data analytics, consider giving this repository a ⭐.

**Turning financial data into meaningful business insights.** 📊🇮🇳
