# Employee Attrition Analytics: Uncovering Why Employees Leave

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Power BI](https://img.shields.io/badge/PowerBI-Dashboard-yellow)
![Executive Overview](./powerbi/screenshots/executive_overview.png)
![Status](https://img.shields.io/badge/Status-Completed-success)

An end-to-end HR analytics project combining **Python (EDA + statistical testing + machine learning)** with an **interactive Power BI dashboard**, built on the IBM HR Analytics Employee Attrition dataset. The project moves from raw data to a tested, quantified, and actionable set of retention recommendations.

Companion project: **[Retail Profitability Analysis](https://github.com/sagar002108/superstore-sales-analysis)** (SQL, PostgreSQL, Tableau)

## Business Problem

Employee attrition drives up recruitment costs, lowers productivity, and disrupts team continuity. This project analyzes 1,470 employee records to answer:

1. How big is the attrition problem, and where is it concentrated?
2. Which workplace and demographic factors are statistically associated with attrition?
3. Can attrition be predicted — and if so, which model actually identifies at-risk employees?
4. What should HR prioritize to reduce voluntary turnover?

## Tools & Techniques

| Category | Tools / Methods |
|---|---|
| Data Cleaning & EDA | Python, Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Statistical Testing | Chi-square test of independence, Cramér's V, Welch's independent-samples t-test |
| Machine Learning | Logistic Regression, Random Forest (scikit-learn) |
| Dashboarding | Power BI (DAX measures, custom sort orders, multi-page report) |
| Environment | Google Colab, Power BI Desktop |

## Dataset

**Source:** [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) (Kaggle)
**Size:** 1,470 employees × 35 attributes, no missing values, no duplicates.

Three constant-value columns (`EmployeeCount`, `Over18`, `StandardHours`) were dropped during cleaning as they carried no analytical value.

**Engineered features:**
- `AgeGroup` — 18-25, 26-35, 36-45, 46-55, 56+
- `IncomeBand` — Low (<5,000), Medium (5,000-10,000), High (10,000-15,000), Very High (>15,000), based on business-defined salary bands rather than dataset quartiles, for stakeholder interpretability
- `TenureGroup` — New (0-2y), Early Career (2-5y), Experienced (5-10y), Veteran (10y+)

## Methodology

### 1. Data Quality Assessment
Verified shape, data types, nulls, duplicates, and constant columns before any analysis began.

### 2. Exploratory Data Analysis
Structured around specific business questions rather than exhaustive charting:
- Overall attrition rate
- Attrition by department and job role
- Attrition by overtime status, income band, work-life balance, and job satisfaction

### 3. Statistical Hypothesis Testing
- **Chi-square test of independence** — tested whether OverTime and Attrition are associated (χ² = 87.56, p < 0.001, statistically significant). **Cramér's V = 0.244** was calculated separately to quantify effect size (modest), illustrating that statistical significance and practical effect size are distinct.
- **Welch's t-test** — tested whether Monthly Income differs significantly between employees who left and stayed (Levene's test first confirmed unequal variances; t = 7.48, p < 0.001). Employees who left earned ~30% less on average.

### 4. Predictive Modeling
Two classifiers were trained and compared — **not just on accuracy, but on recall**, since in a retention context, failing to flag an at-risk employee is more costly than over-flagging a low-risk one.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.75 | 0.34 | **0.62** | 0.44 | 0.80 |
| Random Forest | 0.84 | 0.44 | **0.09** | 0.14 | 0.77 |

**Logistic Regression was selected as the preferred model.** Despite lower raw accuracy, it correctly identifies 62% of employees who actually leave, versus just 9% for Random Forest — Random Forest's higher accuracy is driven almost entirely by predicting the majority class.

To keep coefficients interpretable, engineered duplicate features (`AgeGroup`, `IncomeBand`, `TenureGroup`) were excluded from the modeling dataset, since they overlap with their raw counterparts (`Age`, `MonthlyIncome`, `YearsAtCompany`) and were found to introduce multicollinearity.

## Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Overall attrition rate is **16.12%** (237 of 1,470 employees) | KPI |
| 2 | Sales Representatives have the highest attrition of any job role (**39.76%**) | Groupby analysis |
| 3 | Employees working overtime are over **2x** as likely to leave | Chi-square (χ²=87.56, p<0.001), Odds Ratio ≈ 2.16 |
| 4 | The OverTime–Attrition association, while significant, has a **modest effect size** | Cramér's V = 0.244 |
| 5 | Employees who left earned **significantly less** on average ($4,787 vs $6,833) | Welch's t-test (t=7.48, p<0.001) |
| 6 | Logistic Regression is the more useful predictive model for this business problem | Recall: 62% vs 9% (Random Forest) |
| 7 | Top predictors of attrition: OverTime, frequent business travel, Laboratory Technician / Sales Representative roles, low job level | Logistic Regression odds ratios |
| 8 | Top protective factors: longer total working years, high job/environment satisfaction | Logistic Regression odds ratios |

## Power BI Dashboard

A 4-page interactive dashboard built on the cleaned dataset:

1. **Executive Overview** — KPI cards (Total Employees, Attrition Rate, Retention Rate, Avg Income, Avg Tenure), attrition by department and job role, attrition split donut chart, and slicers (Department, Gender, Age Group, Job Role).
2. **Attrition Drivers** — Attrition rate broken down by OverTime, Income Band (business-defined, custom sort order), Work-Life Balance, and Job Satisfaction.
3. **Predictive Insights** — Model comparison table, top risk factors by odds ratio, and a written model-selection rationale.
4. **Recommendations** — Key findings, priority actions, and business impact summary.

📄 Full dashboard preview (all 4 pages): `/powerbi/dashboard_export.pdf`
📁 Interactive file: `/powerbi/hr_attrition_dashboard.pbix` (requires Power BI Desktop, free to download)

## Recommendations

1. **Review overtime policy and workload distribution**, particularly within Sales and Laboratory Technician roles, where both overtime prevalence and attrition are highest.
2. **Review compensation structure** for lower-income employees, given the significant income gap between those who left and stayed.
3. **Strengthen onboarding and early engagement** for employees under 2 years of tenure — the highest-risk group by age and tenure.
4. **Establish manager check-ins** tied to job satisfaction and environment satisfaction scores, both shown to be protective factors.
5. **Monitor frequent business travelers** for signs of burnout, given their elevated attrition risk.

## Project Structure
## 📁 Project Structure

```text
employee-attrition-analytics/
│
├── data/
│   └── hr_attrition_cleaned.csv          # Cleaned dataset used for analysis and Power BI
│
├── notebooks/
│   └── attrition_analysis.ipynb          # Python notebook (EDA, statistical analysis, ML)
│
├── powerbi/
│   ├── hr_attrition_dashboard.pbix       # Power BI dashboard
│   └── dashboard_export.pdf              # Dashboard export (PDF)
│
└── README.md                             # Project documentation

## A Note on Interpretation

Throughout this project, statistical associations are described as such — not as causal claims. Where a result is statistically significant but modest in practical effect (e.g., Cramér's V for OverTime), both figures are reported together, since significance and effect size answer different questions and neither alone tells the full story.

## Contact

**Sagar R**
📧 sagarr212000@gmail.com
🔗 LinkedIn: [linkedin.com/in/sagar-r-692904259](https://www.linkedin.com/in/sagar-r-692904259)
💻 GitHub: [github.com/sagar002108](https://github.com/sagar002108)