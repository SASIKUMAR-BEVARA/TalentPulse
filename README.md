# TalentPulse: An Integrated People Analytics & Workforce Optimization Platform

**Domain:** HR Tech / People Analytics  
**Batch Name:** PDA 89  
**Developer:** BEVARA SASI KUMAR  

---

## 📌 Project Overview
TalentPulse is an end-to-end data analytics platform designed to transform raw human resource data into actionable business intelligence. Following a structured 7-stage Data Analytics Life Cycle (DALC), the platform processes core workforce metrics—such as department distribution, performance ratings, and tenure data—to build an interactive, data-driven system. It enables management to optimize workforce planning, track employee performance metrics metrics, and analyze historical attrition trends seamlessly.

---

## ⚙️ Technology Stack
To ensure a reliable, efficient, and cost-effective deployment without enterprise warehouse complexity, the project leverages:
*   **Database & Querying:** Microsoft Excel (Initial Ingestion) & SQLite (Relational Database Management)
*   **Data Processing & Analytics:** Python (Pandas & NumPy for Data Profiling, Cleaning, and Exploratory Data Analysis)
*   **Visualization & Reporting:** Power BI / Streamlit (Interactive executive dashboards and manager reporting tools)

---

## 🔄 Data Analytics Life Cycle (DALC) Framework
The project is executed systematically across the 7 critical stages of the data analytics life cycle:
1.  **Business Understanding & Problem Definition:** Identifying unmonitored turnover trends, reactive decision-making gaps, and disconnected performance tracking.
2.  **Data Acquisition & Understanding:** Sourcing historical HR features and records safely from curated Kaggle open-source datasets.
3.  **Data Preparation & EDA:** Cleaning text fields, handling null termination entries for active employees, dropping redundant indicators, and establishing data types via Python.
4.  **Modeling & Analysis:** Engineering relational database structures in SQLite and writing specialized SQL queries to compute cross-department analytics.
5.  **Validation & Interpretation:** Reviewing business logic constraints, verifying aggregation calculations, and extracting strategic data insights.
6.  **Deployment & Communication:** Launching interactive analytical views and dashboard reports tailored for manager review.
7.  **Monitoring & Maintenance:** Ensuring pipeline consistency and setting up structural logs for continuous dataset updates.

---

## 📂 Repository Structure
```text
├── data/                  # Raw and processed Kaggle datasets
├── scripts/               # Python scripts for data cleaning & profiling
├── database/              # SQLite database files and SQL query logs
├── dashboard/             # Power BI templates or Streamlit application files
├── documentation/         # Project architectures, presentations, and wireframes
└── README.md              # Project documentation homepage
