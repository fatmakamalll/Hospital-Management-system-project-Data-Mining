# 🏥 Hospital Management System — Data Mining & Healthcare Analytics

> **An end-to-end healthcare data analytics project integrating relational database design, SQL analytics, exploratory data analysis, data mining, and interactive Power BI visualization.**

## 📌 Project Overview

The **Hospital Management System — Data Mining Project** is an end-to-end healthcare analytics project designed to demonstrate how structured healthcare data can be transformed into operational insights.

The project combines two complementary perspectives:

1. **Hospital Database Analysis & Design**

   * Entity-Relationship Diagram (ERD)
   * Relational database design
   * SQL implementation
   * Operational and analytical SQL queries
   * Healthcare workflow modeling

2. **Healthcare Data Mining & Analytics**

   * Data quality assessment
   * Data cleaning and preprocessing
   * Exploratory Data Analysis (EDA)
   * Feature analysis and ranking
   * Hospital length-of-stay analysis
   * Power BI data modeling and dashboarding
   * Orange Data Mining workflow

The overall objective is to demonstrate how healthcare data can support better operational understanding, resource planning, and data-driven decision-making.

---

## 🎯 Project Objectives

The project was developed to:

* Design a structured relational database for hospital operations.
* Model relationships between patients, doctors, departments, appointments, treatments, and billing.
* Implement analytical SQL queries for realistic hospital-management scenarios.
* Assess and improve data quality through preprocessing.
* Explore relationships between patient, admission, hospital, and stay-related variables.
* Identify important factors associated with hospital length of stay.
* Build a data-mining workflow using Orange.
* Develop an interactive Power BI dashboard for healthcare analytics.
* Translate analytical results into operational insights.

---

## 🏗️ Project Architecture

The project follows the following analytical pipeline:

```text
                    ┌──────────────────────┐
                    │   Hospital Data      │
                    └──────────┬───────────┘
                               │
              ┌────────────────┴────────────────┐
              │                                 │
              ▼                                 ▼
     ┌─────────────────┐              ┌─────────────────┐
     │ Database Design  │              │ Analytical Data │
     │      + SQL       │              │   host_train    │
     └────────┬────────┘              └────────┬────────┘
              │                                │
              ▼                                ▼
        ┌───────────┐                  ┌─────────────────┐
        │    ERD    │                  │ Data Cleaning   │
        └───────────┘                  └────────┬────────┘
                                                │
                                                ▼
                                       ┌─────────────────┐
                                       │      EDA        │
                                       └────────┬────────┘
                                                │
                              ┌─────────────────┼─────────────────┐
                              │                 │                 │
                              ▼                 ▼                 ▼
                         SQL Analytics      Orange Mining     Power BI
                              │                 │                 │
                              └─────────────────┼─────────────────┘
                                                │
                                                ▼
                                      ┌──────────────────┐
                                      │ Healthcare       │
                                      │ Insights         │
                                      └──────────────────┘
```

---

# 🗄️ Part 1 — Hospital Database Design

## ERD & Relational Model

The database models the main entities required for hospital operations.

### Core entities

* **Doctors**
* **Patients**
* **Departments**
* **Appointments**
* **Treatments**
* **Bills**

### Main relationships

| Relationship             | Cardinality |
| ------------------------ | ----------- |
| Department → Doctors     | 1 : M       |
| Doctor → Appointments    | 1 : M       |
| Patient → Appointments   | 1 : M       |
| Appointment → Treatments | 1 : M       |
| Patient → Bills          | 1 : M       |
| Treatments ↔ Bills       | M : N       |

The modeled workflow is:

```text
Patient Registration
        ↓
Appointment Scheduling
        ↓
Doctor Visit
        ↓
Treatment
        ↓
Billing
        ↓
Payment
```

---

# 🧮 SQL Analytics

The project implements a collection of healthcare-oriented SQL analytical queries and reusable views.

### Q1 — Patient Registry

Creates a reusable patient registry view containing:

* Patient ID
* Full name
* Gender
* Date of birth
* City
* Phone
* Registration date
* Calculated age

---

### Q2 — Daily Doctor Schedule

Provides:

* Doctor name
* Department
* Appointment time
* Patient name
* Appointment status

The project also includes a reusable daily schedule view.

---

### Q3 — Appointment No-Show Rate

Calculates:

```text
No-Show Rate =
No-Shows / Total Appointments × 100
```

The analysis is performed over the latest three-month period in the dataset.

---

### Q4 — Patient Visit Summary

Provides a patient-level summary including:

* Total visits
* Last visit date
* Last doctor seen
* Last diagnosis

---

### Q5 — Repeat Visitors

Identifies patients with more than four visits during the latest six-month period and returns their contact information and visit history.

---

### Q6 — Prescription Analytics

Identifies the top 10 most prescribed medications during the latest 90-day period and associates them with the department most frequently prescribing them.

---

### Q7 — Laboratory Turnaround Time

Calculates average turnaround time for treatment/test records using the available appointment and treatment timestamps.

---

### Q8 — Invoice Aging

Creates an accounts-receivable aging view for unpaid invoices.

Aging buckets:

```text
0–30 days
31–60 days
61–90 days
90+ days
```

---

### Q9 — Revenue & Payment Breakdown

Produces a monthly financial summary containing:

* Total billed amount
* Total paid amount
* Outstanding amount
* Cash payments
* Credit-card payments
* Insurance payments

---

### Q10 — Doctor Performance

Creates a physician-level performance report containing:

* Total appointments
* Completed visits
* No-shows
* Total billed amount
* Patient waiting-time field when available

---

# 📊 Part 2 — Healthcare Data Mining

## Dataset

The analytical component uses the hospital length-of-stay dataset:

```text
Records: 318,438
Features: 18
Target: Stay_Days
```

Important variables include:

* `Hospital_code`
* `Hospital_type_code`
* `City_Code_Hospital`
* `Hospital_region_code`
* `Available_Extra_Rooms_in_Hospital`
* `Department`
* `Ward_Type`
* `Ward_Facility`
* `Bed_Grade`
* `City_Code_Patient`
* `Type of Admission`
* `Illness_Severity`
* `Patient_Visitors`
* `Age`
* `Admission_Deposit`
* `Stay_Days`

The analytical objective is to understand the factors associated with **hospital length of stay**.

---

# 🧹 Data Cleaning & Preprocessing

The EDA identified several data-quality issues.

### Data-type corrections

Several variables were initially represented using inappropriate data types.

Examples include:

* Hospital identifiers stored as numeric values
* Hospital type represented numerically despite being categorical
* Hospital city and region represented as categorical codes
* Bed grade represented numerically despite being categorical
* Patient ID treated as an identifier rather than a continuous feature
* Age stored as an object/category
* Stay duration represented as ordered categories

These variables were converted into appropriate analytical representations.

---

## Missing Values

The dataset contains missing values including:

* `City_Code_Patient`: approximately 4,532 missing values
* `Bed_Grade`: approximately 113 missing values

The project applies datatype-appropriate imputation strategies rather than dropping the affected records.

---

## Outlier Analysis

The project evaluates unusual observations rather than automatically deleting them.

### Available Extra Rooms

Extreme values were retained because they can represent legitimate hospital capacity differences.

### Patient Visitors

Extremely high visitor counts were identified as rare observations and a percentile-based capping strategy was considered.

### Admission Deposit

The distribution is highly skewed, so a logarithmic transformation was considered more appropriate than simply removing high-value observations.

---

# 🔎 Exploratory Data Analysis

EDA was performed using distributions, box plots, mosaic plots, correlation analysis, and feature-ranking techniques.

## Key Findings

### 1. Length of Stay

The most common hospital stay category is:

**21–30 days**

followed by:

**11–20 days**

The dataset also contains a smaller number of very long stays exceeding 100 days.

---

### 2. Patient Visitors & Length of Stay

The analysis identifies:

```text
Patient_Visitors ↔ Stay_Days
Spearman correlation ≈ 0.544
```

This is reported as the strongest relationship in the analyzed feature matrix.

Patients with longer stays tend to have more visitors.

---

### 3. Illness Severity

The analysis indicates that illness severity has relatively weak linear relationships with several other variables in the dataset.

However, categorical/visual analysis suggests differences in stay-duration patterns across severity groups.

---

### 4. Admission Type

The project identifies **Trauma** as the dominant admission type across the analyzed severity categories.

The reported proportions are approximately:

* Trauma: 47.8%
* Emergency: 36.9%
* Urgent: 15.2%

---

### 5. Department Distribution

The dashboard analysis reports:

* Gynecology: 78.3%
* Anesthesia: 9.3%
* Radiotherapy: 9.0%
* TB & Chest: 3.0%
* Surgery: 0.4%

---

### 6. Age & Hospital Stay

The EDA indicates that older patient groups tend to show slightly longer hospital stays.

---

# 🟠 Orange Data Mining

The project includes an Orange workflow for healthcare data exploration and preprocessing.

### Workflow components

```text
File
 │
 ├── Data Info
 ├── Data Table
 ├── Feature Statistics
 ├── Select Columns
 │      │
 │      ▼
 │    Impute
 │      │
 │      ├── Distributions
 │      ├── Box Plot
 │      ├── Mosaic Display
 │      ├── Rank
 │      └── Data Table
 │
 └── Edit Domain
        │
        └── Box Plot
```

The workflow is used for:

* Dataset inspection
* Feature understanding
* Missing-value handling
* Variable selection
* Distribution analysis
* Relationship analysis
* Feature ranking
* Visualization

### Feature Importance

The project identifies **Visitors with Patient** as the most influential feature in the feature-ranking analysis for the length-of-stay target.

> **Important:** The current Orange workflow included in this repository focuses on preprocessing, visualization, and feature ranking. A fully evaluated Decision Tree pipeline should only be described as implemented if the corresponding model/evaluation workflow is included.

---

# 📈 Power BI Analytics

The Power BI component uses a **star-schema-oriented analytical model**.

The project separates the source data into fact and dimension tables and uses Power Query references rather than duplicating the original source query.

### Dashboard KPIs

The dashboard contains:

* Total Cases
* Total Patients
* Average Admission Deposit
* Emergency Admission %

### Main Visualizations

* Cases by Department
* Illness Severity Distribution
* Admission Type Distribution
* Patient Age Profile
* Length-of-Stay Distribution
* Hospital Type × Illness Severity Matrix

### Interactive Filters

Users can filter the dashboard by:

* Department
* Illness Severity
* Admission Type
* Age Group
* Hospital Region

---

# 🧠 Data Modeling Practices

The Power BI model applies several modeling practices:

* Star Schema
* Fact and Dimension separation
* Power Query References
* Disabled source-table loading
* Duplicate removal in dimension tables
* Sort-order columns for categorical fields
* Measures instead of unnecessary calculated columns
* Many-to-one relationships
* Single-direction filtering

---

# 💡 Business Value

Although this is a course project, the analytical workflow demonstrates several real-world healthcare analytics use cases.

### Hospital Operations

Understanding length-of-stay patterns can support:

* Bed-capacity planning
* Resource allocation
* Staff planning
* Operational monitoring

### Patient Flow

No-show and appointment analytics can support:

* Scheduling optimization
* Appointment utilization
* Patient-flow monitoring

### Financial Operations

Revenue and invoice-aging analysis can support:

* Outstanding-payment monitoring
* Payment-method analysis
* Financial reporting

### Clinical Operations

Patient-visit and treatment analysis can support:

* Patient-history monitoring
* Treatment tracking
* Operational performance analysis

---

# 🛠️ Technology Stack

| Tool                   | Purpose                                          |
| ---------------------- | ------------------------------------------------ |
| **SQL Server / SSMS**  | Database implementation and analytical SQL       |
| **SQL**                | Healthcare operational analytics                 |
| **Python / EDA**       | Data exploration and preprocessing               |
| **Orange Data Mining** | Visual data mining and feature analysis          |
| **Power BI**           | Data modeling, DAX and interactive visualization |
| **ERD**                | Database architecture and relationship modeling  |

---

# 📁 Repository Structure

```text
hospital-management-data-mining/
│
├── database/
│   ├── Project_Queries.sql
│   └── ERD/
│
├── data_analysis/
│   ├── notebooks/
│   └── scripts/
│
├── orange/
│   └── Final_DM_ORANGE_Project.ows
│
├── powerbi/
│   └── Hospital_Management_System.pbix
│
├── reports/
│   ├── Hospital_Management_System_Report.pdf
│   ├── Hospital_Management_System_Presentation.pdf
│   └── SQL_Questions.pdf
│
├── assets/
│   ├── dashboard.png
│   ├── erd.png
│   └── orange_workflow.png
│
├── data/
│   └── README.md
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 🚀 How to Run the Project

## 1. Database

Open SQL Server Management Studio and execute the database implementation scripts.

Then run:

```text
database/Project_Queries.sql
```

The script creates and executes the analytical views and queries.

---

## 2. Exploratory Data Analysis

Open the EDA notebook/script located under:

```text
data_analysis/
```

Use the provided hospital dataset as the input source.

---

## 3. Orange

Open:

```text
orange/Final_DM_ORANGE_Project.ows
```

in Orange Data Mining.

Update the dataset path in the File widget if required.

---

## 4. Power BI

Open:

```text
powerbi/Hospital_Management_System.pbix
```

and refresh the data source if the original dataset location has changed.

---

# ⚠️ Data & Privacy

The repository should not contain real patient-identifiable information.

If the dataset is provided by the course or a third-party source, the raw dataset should only be committed when redistribution is permitted.

Otherwise, place a `README.md` inside the `data/` directory explaining where the dataset should be obtained and how it should be placed locally.

Example:

```text
data/
└── README.md

The raw dataset is not included in this repository.
Place host_train.csv in this directory before running the analysis.
```

---

# 🔬 Limitations

Several limitations should be considered when interpreting the results:

* The analytical dataset represents historical hospital cases and may not represent every healthcare environment.
* The available variables limit the types of clinical conclusions that can be drawn.
* Some relationships are observational and should not be interpreted as causal.
* The current dataset does not provide sufficient temporal information for a complete time-series analysis.
* Patient waiting-time analysis is limited because check-in time is not available.
* Additional validation would be required before deploying any predictive model in a real healthcare environment.

---

# 🔮 Future Improvements

Potential extensions include:

* Add a dedicated Date dimension for time-based analytics.
* Implement Row-Level Security in Power BI.
* Normalize admission type and illness severity into dedicated dimensions.
* Add patient segmentation.
* Build a fully evaluated machine-learning pipeline for length-of-stay prediction.
* Compare Decision Tree, Random Forest, Gradient Boosting, and other suitable classifiers.
* Perform cross-validation and hyperparameter tuning.
* Report classification metrics such as Accuracy, Precision, Recall, F1-score, and ROC-AUC where appropriate.
* Add explainability techniques such as feature importance and SHAP.
* Publish the dashboard through Power BI Service with scheduled refresh.

---

# 🎓 Academic Context

This project was developed as a **Data Mining & Visualization course project**.

The course project requirements covered:

* Database analysis and design
* ER diagram
* Database implementation
* CRUD operations
* SQL analytical questions
* Complete EDA
* Orange workflows
* Python analysis
* Data visualization

---

# 👥 Project Team

* Nada Khaled
* Norhan Abdelkhaleq
* Neama Eid
* Fatma Youssef
* Mona Yasser
* Hager Roshdy

**Supervisor:** Dr. Mohamed Elshafey

---

# 📚 Project Documentation

The repository contains:

* Complete project report
* Project presentation
* SQL analytical queries
* Orange workflow
* Power BI dashboard
* Database design documentation

---

## ⭐ Key Takeaway

This project demonstrates an end-to-end analytical workflow:

```text
Healthcare Data
      ↓
Database Design
      ↓
SQL Analytics
      ↓
Data Quality
      ↓
EDA
      ↓
Data Mining
      ↓
Feature Analysis
      ↓
Power BI Modeling
      ↓
Interactive Dashboard
      ↓
Healthcare Insights
```

The project demonstrates how data engineering, database systems, exploratory analysis, data mining, and business intelligence can work together to transform healthcare data into actionable analytical insights.
