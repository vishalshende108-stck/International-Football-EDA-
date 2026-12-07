# International Football Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Visualization](https://img.shields.io/badge/Matplotlib%20%7C%20Seaborn-EDA-2ca02c)

An end-to-end exploratory data analysis of international men's football matches, goalscorers, and penalty shootouts using Python (`pandas`, `matplotlib`, and `seaborn`). This project explores historical match outcomes, home-field advantage, goal-timing distributions, set-piece shares, and penalty shootout trends across competitions and national teams.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Datasets](#datasets)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Key Exploratory Findings](#key-exploratory-findings)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Next Steps](#next-steps)

---

## Project Overview

The goal of this analysis is to inspect, clean, merge, and visualize three relational international football datasets to uncover key trends driving match results, scoring dynamics, and penalty shootout outcomes.

---

## Datasets

| Dataset | Rows | Columns | Date Coverage | Key Variables & Data Quality Notes |
| :--- | :---: | :---: | :---: | :--- |
| **`results.csv`** | 47,598 | 9 | Historical–2024 | `date`, `home_team`, `away_team`, `home_score`, `away_score`, `tournament`, `city`, `country`, `neutral` (`20` duplicate `(date, home_team, away_team)` keys). |
| **`goalscorers.csv`** | 44,362 | 8 | Historical–2024 | `date`, `home_team`, `away_team`, `team`, `scorer`, `minute`, `own_goal`, `penalty` (linked to competitions via `results.csv`). |
| **`shootouts.csv`** | 645 | 5 | 1967–2024 | `date`, `home_team`, `away_team`, `winner`, `first_shooter` (`64.34%` missing `first_shooter`; `230` populated records). |

---

## Data Cleaning & Preparation

1. **Date Standardization:** Converted `date` columns across all three files using `pd.to_datetime()` to support decade and year-level aggregations.
2. **Duplicate Match Key Audit:** Identified and deduplicated `20` logical `(date, home_team, away_team)` duplicate keys in `results.csv` prior to joining with `goalscorers.csv` and `shootouts.csv`.
3. **Missing Value Handling:** Filtered `shootouts.csv` to the `230` populated rows when evaluating `first_shooter` win rates (`415` missing values).
4. **Relational Joins:** Merged `goalscorers.csv` and `shootouts.csv` (`643` of `645` matched) with `results.csv` on `(date, home_team, away_team)` to attach competition names.

---

## Key Exploratory Findings

### 1. Match Outcomes & Venue Impact (`results.csv`)
* **Home-Soil Advantage:** Teams playing on home soil win **50.7%** of matches versus **44.2%** on neutral ground—a **+6.5 percentage point** advantage.

### 2. Goalscoring Patterns (`goalscorers.csv`)
* **Qualifiers Dominate Goal Volume:** **FIFA World Cup qualification** (**22,724 goals**, **51.22%**) and **UEFA Euro qualification** (**7,987 goals**, **18.00%**) account for nearly **70%** of recorded goals, ahead of **Copa América** (**2,741**) and the **FIFA World Cup** (**2,720**).
* **Top Scoring Teams:** **Brazil** leads all nations with **1,051 goals** (**2.37%** share), followed closely by **Germany** (**974**), **Argentina** (**948**), **Spain** (**894**), **Mexico** (**852**), and the **Netherlands** (**851**).
* **Goal Timing & Stoppage-Time Spikes:** Regulation goals (`1'–90'`, mean **49.71'**, median **51.0'**) rise steadily toward full time and peak in minutes **85'–90'** (**4,150 goals**, **10.7%**), with a secondary surge at **40'–45'** (**2,872 goals**) reflecting late-half pressure and stoppage-time reporting conventions.
* **Penalties vs. Own Goals:** Across top competitions, penalties (**6.17%–9.68%**) occur roughly **3x to 5x** more often than own goals (**1.53%–2.96%**), led by the **UEFA Nations League** (**9.68%** penalties, **2.96%** own goals).

### 3. Penalty Shootout Trends (`shootouts.csv`)
* **Top Shootout Competitions:** **Friendlies** (**81**), **COSAFA Cup** (**63**), **African Cup of Nations** (**44**), **FIFA World Cup** (**35**), and **Copa América** (**33**) produce the highest numbers of shootout deciders.
* **Growth Over Decades:** Penalty shootouts rose from **1** in the 1960s and **38** in the 1970s to **144** in the 2000s and **151** in the 2010s (**88** recorded so far in the 2020s).
* **Leading Shootout Nations:** **Argentina** (**15/23**, **65.22%** win rate) and **South Korea** (**15/25**, **60.00%**) top all teams in shootout wins, followed by **Egypt** (**14/24**) and **Zambia** (**14/25**).
* **First-Shooter Edge:** Where `first_shooter` is recorded (`n = 230`), the team kicking first won **124** times (**53.91%**) and lost **106** times (**46.09%**).

---

## Project Structure

```text
├── data/
│   ├── results.csv
│   ├── goalscorers.csv
│   └── shootouts.csv
├── notebooks/
│   └── international_football_eda.ipynb   # Full EDA code & visualizations
├── outputs/
│   └── plots/                             # Exported 300 DPI PNG charts
├── presentation/
│   └── football_eda_findings.pptx         # Executive presentation deck
└── README.md