# Smoking and Health Analysis Dashboard

An interactive Excel data analysis project and executive dashboard examining the impact of smoking habits on cardiovascular and respiratory health metrics across 300 participants.

## Repository Contents

* `Smoking_and_Health_Analysis.xlsx` — Complete Excel workbook featuring an executive dashboard, dynamic formula-driven summary tables, and the underlying clinical survey dataset.

## Workbook Structure

* **`Dashboard` Tab:** Executive KPI cards (**Total Participants**, **Active Smoker Rate**, **Average Lung Capacity FEV1%**, and **High-Risk Participants**), key takeaway highlights, and visual charts comparing vitals across smoking statuses, health risk tiers, age groups, and reported medical conditions.
* **`Health_Summary` Tab:** Dynamic summary tables powered by `COUNTIF`, `COUNTIFS`, and `AVERAGEIF` formulas breaking down participant demographics, vitals, and risk categories with conditional formatting data bars.
* **`Survey_Data` Tab:** 300 structured participant records including `Age`, `Gender`, `Region`, `Smoking_Status`, `Cigarettes_Per_Day`, `Years_Smoking`, `Resting_Heart_Rate_BPM`, `Systolic_BP_mmHg`, `Lung_Capacity_FEV1_Pct`, `Respiratory_Condition`, and dynamic formulas calculating individual `Health_Risk_Score` and `Risk_Category`.

## Key Analytical Insights

* **Vitals & Lung Capacity Impact:** Compares resting heart rate, systolic blood pressure, and lung capacity (`FEV1%`) across *Never Smoked*, *Former Smoker*, and *Current Smoker* groups to quantify physiological strain.
* **Risk Stratification:** Automatically classifies participants into *Low Risk*, *Moderate Risk*, and *High Risk* tiers based on smoking intensity, duration, blood pressure, and lung capacity.
* **Demographic & Condition Trends:** Identifies high-risk age brackets and tracks the prevalence of conditions such as Chronic Bronchitis, COPD, Hypertension, and Asthma among active and former smokers.

## How to Use

1. Click on `Smoking_and_Health_Analysis.xlsx` in the repository file list above.
2. Select **Download** (or **View raw**) to save the workbook locally.
3. Open the file in **Microsoft Excel** (or **Power BI Desktop** using the `Survey_Data` sheet) to explore the charts, filters, and dynamic formulas.

## Tools Used

* **Microsoft Excel** — Data modeling, dynamic formulas (`COUNTIFS`, `AVERAGEIF`), conditional formatting, and dashboard visualization
* **GitHub** — Project hosting and submission
