# End-to-End Strategic Diagnostic & User Retention Analysis (RappiPlus)

## 📌 Project Overview
This capstone project provides a comprehensive business diagnostic for **RappiPlus**, focusing on user acquisition funnels, cohort retention behavior, and checkout conversion optimization. The objective was to identify key friction points in the user journey and statistically validate product improvements.

## 🛠️ Tools & Technologies
* **SQL:** Data extraction, user funnel construction, and cohort retention analysis (CTEs, Joins, Window Functions).
* **Python (Pandas, NumPy, SciPy):** Data cleaning, exploratory data analysis (EDA), and statistical hypothesis testing (A/B testing).
* **Tableau:** Interactive executive dashboards for KPI monitoring.

## 🔍 Methodology
1. **Funnel & Cohort Analysis (SQL):** Mapped user progression from app registration to completed purchase and calculated monthly retention rates across user cohorts.
2. **Data Wrangling & EDA (Python):** Handled missing values, standardized data types, and analyzed behavioral differences across user segments.
3. **A/B Testing Validation (Python):** Formulated null ($H_0$) and alternative ($H_1$) hypotheses to evaluate a new checkout experience. Checked variance homogeneity (Levene's test) and applied two-proportion z-tests and t-tests ($\alpha = 0.05$).
4. **Executive Reporting (Tableau):** Designed a two-view interactive dashboard allowing stakeholders to filter conversion and retention metrics by region and device.

## 💡 Key Findings & Recommendations
* **Bottleneck Identified:** The highest drop-off occurred between `[Step A, e.g., Cart Addition]` and `[Step B, e.g., Payment Confirmation]`, representing a `[X%]` loss.
* **A/B Test Result:** The treatment group demonstrated a statistically significant `[+X%]` lift in checkout conversion ($p < 0.05$) without negatively impacting average order value.
* **Recommendation:** Roll out the updated checkout flow to 100% of users and implement targeted onboarding incentives during Week 1 to improve Day-30 cohort retention.

## 📊 Dashboard Preview
*(Insert screenshot of your Tableau dashboard here or link to Tableau Public)*
