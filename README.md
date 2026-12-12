# 🏘️ Baseline Community Safety Perception Survey: Lindi, Kibera

![Status](https://img.shields.io/badge/status-completed-brightgreen)
![Respondents](https://img.shields.io/badge/respondents-387-blue)
![Tools](https://img.shields.io/badge/tools-SurveyMars%20%7C%20Excel%20%7C%20SPSS-orange)
![Location](https://img.shields.io/badge/location-Lindi%2C%20Kibera%2C%20Nairobi-green)

---

## 📌 Project Overview

This project is a **baseline study of how residents of Lindi Location, Kibera (Nairobi, Kenya) perceive safety and security in their community**. The findings are meant to guide future community safety programmes and actions.

I led the project from start to finish:

- **Designed** the data collection tool on the **SurveyMars** platform
- **Trained** the data collectors on ethical, consistent data collection
- **Cleaned and quality-checked** the data in **Microsoft Excel**
- **Analysed** the data statistically in **IBM SPSS Statistics**
- **Reported** the findings in a structured analysis report

**Sample size:** 387 respondents
**Study area:** Lindi, Kibera, Nairobi County, Kenya
**Data collection period:** [Month Year – Month Year]
**Study type:** Cross-sectional baseline survey

### Headline Findings

| Indicator | Result |
|---|---|
| Feel safe walking alone **by day** | **89.9%** |
| Feel safe walking alone **after dark** | **26.9%** |
| Experienced or know someone who experienced an incident in the past 6 months | **72.9%** |
| Most common incident: theft/robbery | **59.4%** |
| First point of contact: elders or family/friends | **82.9%** |
| First point of contact: police or community policing group | **14.0%** |
| Rate peace structures effective (among those with an opinion) | **94.7%** |
| Rate police effective (among those with an opinion) | **59.7%** |
| Aware of peace structures | **70.8%** |
| Aware of women's groups | **17.6%** |
| Top community challenge: unemployment | **88.9%** |
| Top community challenge: drugs and alcohol | **77.8%** |
| Most helpful intervention: sports | **77.0%** |
| Second most helpful: lighting improvements | **54.8%** |

---

## 🎯 Objectives

### General Objective
To establish a baseline understanding of community perceptions of safety and security in Lindi, Kibera.

### Specific Objectives
1. To assess how safe residents feel during the day compared with after dark.
2. To establish how common safety incidents have been in the past 6 months and which types are most frequent.
3. To identify who residents turn to first when faced with a safety concern.
4. To assess awareness of, and perceived effectiveness of, community peace structures, the police and other local groups.
5. To examine the level of youth and community involvement in safety initiatives.
6. To identify the main safety challenges and the interventions residents consider most helpful.
7. To provide baseline indicators for monitoring and evaluating future safety programmes.

---

## 🗂️ Project Structure

```
Lindi-Community-Safety-Survey/
│
├── README.md
│
├── 01_survey_design/
│   ├── questionnaire.pdf              # Final survey instrument
│   ├── data_dictionary.xlsx           # Variable names, labels, codes
│   └── consent_form.pdf
│
├── 02_data_collection/
│   ├── enumerator_training_guide.pdf  # Training materials
│   └── field_protocol.pdf
│
├── 03_data_cleaning/
│   ├── raw_export_summary.xlsx        # Summary export from SurveyMars
│   ├── cleaning_log.xlsx              # Every correction and decision
│   └── data_quality_checks.xlsx
│
├── 04_analysis/
│   ├── analysis_syntax.sps            # SPSS syntax file
│   ├── output/                        # SPSS output (.spv / .pdf)
│   └── tables/                        # Exported frequency tables
│
├── 05_reports/
│   └── Lindi_Baseline_Statistical_Analysis.pdf
│
└── docs/
    └── images/
```

> **Note:** Individual-level respondent data is not published, to protect the privacy of participants. Only aggregated outputs are shared.

---

## 🛠️ Methodology

### 1. Survey Design
I designed the questionnaire and built it on **SurveyMars**. It combines:
- Closed-ended questions (single choice)
- Multiple-response ("select all that apply") questions
- Rating-scale questions on safety, effectiveness and involvement
- Open-ended questions for qualitative insight
- Skip logic for follow-up ("if yes") questions

The questionnaire covers: **[e.g. demographics, perceived safety by time of day, incidents experienced, reporting behaviour, trust in institutions, awareness of peace structures, youth involvement, community challenges, suggested solutions]**.

### 2. Enumerator Training
I trained the data collectors on:
- The purpose and content of the survey
- Informed consent and confidentiality
- Neutral question delivery and avoiding leading respondents
- Using the SurveyMars tool in the field
- Handling sensitive topics respectfully

### 3. Data Collection
- **Mode:** [Face-to-face interviews using mobile devices / tablets]
- **Sampling approach:** [e.g. systematic random / purposive / cluster sampling]
- **Respondents:** 387 residents of Lindi, Kibera
- **Eligibility:** [e.g. adult residents aged 18+]

### 4. Data Cleaning and Quality Checks (Excel)
- Checked for duplicates, missing values and invalid entries
- Verified skip-logic consistency
- Recalculated percentages where the response base was wrong (for example, Q17 was recalculated using the **256** respondents who answered "Yes", not all 387)
- Reconciled inconsistencies between related questions (for example, Q30 shows 301 respondents naming sports groups, while only 294 said such groups exist in Q28)
- Documented every change in a cleaning log

### 5. Statistical Analysis (SPSS)
| Analysis | Purpose |
|---|---|
| Frequencies and percentages | Describe responses to each closed question |
| 95% confidence intervals | Show precision of estimates |
| Chi-square goodness-of-fit | Test whether responses were evenly distributed |
| Descriptive statistics (mean, SD, median, skewness) | Summarise the safety, effectiveness and involvement scales |
| Day vs night safety comparison with effect size (Cohen's d) | Quantify the gap in perceived safety |
| Multiple-response analysis | Analyse "select all that apply" questions |
| [Crosstabs, Mann-Whitney U, Kruskal-Wallis, Cronbach's alpha, regression, etc.] | [Add whichever you ran at respondent level] |

---

## 📊 Key Findings

### 🌗 Safety depends heavily on time of day
Almost 9 in 10 residents (**89.9%**) feel safe walking alone during the day, but only about 1 in 4 (**26.9%**) feel safe after dark. The difference is very large (Cohen's d ≈ 2).

### ⚠️ Incidents are common
**72.9%** of respondents said they, or someone they know, experienced at least one safety incident in the last 6 months. **Theft/robbery** was the most common (**59.4%**).

### 🤝 Residents turn to people they know first
**82.9%** go first to elders or family/friends, and only **14.0%** to the police or community policing group.

### 🕊️ Peace structures are trusted more than the police
Among those with an opinion, **94.7%** rate peace structures as effective, compared with **59.7%** for the police.

### 📣 Awareness gaps exist
**70.8%** know of peace structures, but only **17.6%** know of women's groups.

### 🚧 Main challenges and solutions
- Biggest challenges: **unemployment (88.9%)** and **drugs and alcohol (77.8%)**
- Most helpful interventions: **sports (77.0%)** and **improved lighting (54.8%)**

---

## 💡 Recommendations

1. **Improve street lighting** in high-risk areas to address the night-time safety gap.
2. **Strengthen links between police and residents**, since most people turn first to informal contacts.
3. **Build on peace structures** as the most trusted community mechanism.
4. **Raise awareness of women's groups** and other underused support structures.
5. **Invest in youth sports and livelihood programmes** to address unemployment and substance abuse.
6. **Repeat the survey** as an endline to measure change against this baseline.

---

## ⚠️ Limitations

- Findings are based on self-reported perceptions and may be affected by recall or social desirability bias.
- Results apply to Lindi and may not generalise to other parts of Kibera.
- Some follow-up questions had inconsistent response bases, which were corrected during cleaning.
- Open-ended responses are [analysed separately / not included in this report].

---

## 🔒 Ethics and Data Protection

- Participation was voluntary and informed consent was obtained.
- Responses are confidential, and no personally identifying information is shared in this repository.
- Only aggregated results are published.

---

## 🧰 Tools Used

| Stage | Tool |
|---|---|
| Survey design and data collection | SurveyMars |
| Data cleaning and quality checks | Microsoft Excel |
| Statistical analysis | IBM SPSS Statistics |
| Reporting and documentation | PDF report, GitHub |

---

## ▶️ How to Reproduce

1. Review the questionnaire in `01_survey_design/`.
2. Follow the cleaning steps in `03_data_cleaning/cleaning_log.xlsx`.
3. Open `04_analysis/analysis_syntax.sps` in SPSS and run it on your cleaned dataset.
4. Compare your output with the tables in `04_analysis/output/`.

---

## 👤 Author

**[ISAAC OWUOR OMBEDHO]**
[Your Title, e.g. Data Analyst / Monitoring & Evaluation Specialist / Researcher]

📧 Email: kowuorisaac20@gmail.com

*Survey designer · Data collector trainer · Data cleaning and statistical analysis*

---

## 📄 License

[Choose one, e.g. MIT for code or CC BY 4.0 for the report] © [2025] [ISAAC OWUOR OMBEDHO]

---

⭐ *If you find this project useful, please consider giving it a star.*
