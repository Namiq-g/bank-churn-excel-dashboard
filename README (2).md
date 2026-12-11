# Bank Customer Churn Dashboard (Excel)

An interactive Excel dashboard that analyzes why bank customers leave. Built as my first data analytics project using Power Query, PivotTables, PivotCharts and Slicers.

![Dashboard](dashboard.png)

## Project goal

Find out which customer groups are most likely to leave the bank (churn) and present the results in a single, interactive dashboard.

## Dataset

- **Source:** [Churn Modelling on Kaggle](https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling)
- **Size:** 10,000 customers, 14 columns
- **Target column:** `Exited` (1 = customer left, 0 = customer stayed)

| Column | Description |
|---|---|
| `CustomerId` | Unique customer ID |
| `CreditScore` | Customer credit score (300-850) |
| `Geography` | Country (France, Germany, Spain) |
| `Gender` | Male or Female |
| `Age` | Customer age |
| `Tenure` | Years as a bank customer |
| `Balance` | Account balance |
| `NumOfProducts` | Number of bank products used |
| `HasCrCard` | Has a credit card (1/0) |
| `IsActiveMember` | Active member (1/0) |
| `EstimatedSalary` | Estimated annual salary |
| `Exited` | Left the bank (1/0) |

## Tools and skills

- **Power Query:** data import and fixing the decimal separator problem
- **Data cleaning:** checked for duplicates, blanks and unrealistic values
- **Helper columns:** `Status`, `AgeGroup`, `CreditGroup`, `MemberGroup`
- **PivotTables and PivotCharts:** churn rate by country, age group, activity and credit group
- **Slicer:** Gender filter connected to all PivotTables
- **Dashboard design:** KPI cards, charts, written insights

## Method

1. Imported the CSV with Power Query and corrected number formats.
2. Checked data quality (no duplicates, no blank cells).
3. Created helper columns to group age, credit score and member activity.
4. Used the average of `Exited` as the churn rate for each group.
5. Built PivotTables from a shared data source so one Slicer controls all of them.
6. Assembled the dashboard with KPI cards and charts.

## Key insights

1. **Overall churn is 20.37%**, which means about 1 in 5 customers has left the bank.
2. **Germany has the highest churn rate (32.44%)**, about twice as high as France (16.15%) and Spain (16.67%).
3. **Churn rises with age.** Customers aged 60+ churn most (27.95%), followed by 30-59 (22.55%), while 18-29 is lowest (7.56%).
4. **Inactive members leave almost twice as often as active ones** (26.85% vs 14.27%).
5. **Average salary and balance are similar across credit groups.**

*Insights are based on all customers (no Slicer filter applied).*

## Recommendations

Retention efforts should focus on inactive customers, older customers and the German market.

## Repository contents

| File | Description |
|---|---|
| `bank-churn-dashboard.xlsx` | Excel workbook with the dashboard and all PivotTables |
| `dashboard.png` | Dashboard screenshot |
| `README.md` | Project description |

## How to use

1. Download the Excel file.
2. Open the `Dashboard` sheet.
3. Use the **Gender** Slicer to filter all charts and KPI cards.
4. If you update the data, go to `Data → Refresh All`.

## Next steps

- Rebuild the same dashboard in Power BI
- Analyze the same dataset with SQL
