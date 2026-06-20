# 📊 Student Academic Performance Analysis

A statistics group project exploring the factors that influence student academic performance using **R** — covering Exploratory Data Analysis (EDA), hypothesis testing, and visual storytelling through an infographic.

> 📘 Module: Probability and Statistics — Diploma in Computer Science with Artificial Intelligence (Batch 25.1 FT)

---

## 👥 Group Members
- Chethani (048)
- Isurika (029)
- Abhimani (028)

---

## 🎯 Project Overview

This project is split into two parts:

| Coursework | Focus | File |
|---|---|---|
| **CW01** | Exploratory Data Analysis (EDA) — data cleaning, summary statistics, visualizations | `CourceWork01.Rmd` / `.html` |
| **CW02** | Statistical Hypothesis Testing — ANOVA, t-tests, Chi-square | `CourceWork02.Rmd` / `.html` |

The dataset (`Student_Performance.csv`) contains records of **199 students**, including demographics, study habits, attendance, and academic scores across Math, Science, and English.

---

## 🗂 Dataset Variables

- `age`, `gender`, `school_type`, `parent_education`
- `study_hours`, `attendance_percentage`, `internet_access`
- `travel_time`, `extra_activities`, `study_method`
- `math_score`, `science_score`, `english_score`, `overall_score`, `final_grade`

---

## 🔍 CW01 — Exploratory Data Analysis

- Checked and confirmed no missing values
- Converted categorical columns into factors
- Visualized data using:
  - Bar charts & pie charts (Gender, School Type)
  - Histogram (Age distribution)
  - Boxplots (Age, Age by Gender)
  - Scatter plot (Student ID vs Age)
- Generated summary statistics & frequency/cross-tabulation tables

---

## 🧪 CW02 — Hypothesis Testing

Using **attendance percentage as a proxy for stress level** (High <60%, Medium 60–80%, Low >80%):

| Test | Result | Conclusion |
|---|---|---|
| **One-Way ANOVA** — Stress Level vs Overall Score | F = 5.275, p = 0.006 | ✅ Significant difference — low-stress (high-attendance) students perform better |
| **One-Sample t-Test** — Overall Score vs μ = 75 | t = −8.003, p < 0.001 | ✅ Mean overall score is significantly lower than 75 |
| **Chi-Square Test** — Gender vs Parent Education | χ² = 2.82, p = 0.985 | ❌ No significant association between gender and parental education |

---

## 📈 Key Insights (Infographic Summary)

- 📚 Average study hours: **4.28 hrs/day** | Average attendance: **74.94%**
- 🏫 School type split: Private (114) vs Public (85)
- 🚻 Gender breakdown: Male (67), Female (65), Other (67)
- 📉 Students with **higher attendance (lower stress)** consistently scored better
- 🔁 No evidence that gender is linked to parental education level

See `infographic.pdf` for the full visual summary.

---

## 🛠 Tools & Technologies

- **R** (RStudio) — `dplyr`, `ggplot2`
- R Markdown (`.Rmd`) for reproducible reporting
- Statistical methods: EDA, ANOVA, t-test, Chi-square test

---

## 📁 Repository Structure

```
├── CourceWork01.Rmd / .html        # EDA analysis & code
├── CourceWork02.Rmd / .html        # Hypothesis testing & code
├── Student_Performance.csv         # Dataset
├── infographic.pdf                 # Visual summary of findings
├── Final_Student_Academic_Performance_Analysis_Report.pdf  # Full written report
└── README.md
```

---

## 📚 References

- Davis-Kean, P. E. (2005). *Parent Education and Family Income and Their Effect on Child Achievement.* Journal of Family Psychology, 19(2), 294–304.
- Alyami, A., et al. (2021). *Effect of Time-Management on Academic Performance of a Student: A Cross-Sectional Study.* Creative Education, 12(3), 471–485.

---

## 📌 Conclusion

This project highlights that **attendance is the strongest driver of academic performance**, acting as a meaningful (inverse) proxy for student stress. While demographic factors like gender and parental education showed limited direct influence in this dataset, consistent attendance and a low-stress learning environment emerged as the most actionable levers for improving outcomes.
