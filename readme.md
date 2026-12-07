# International Football & Lionel Messi Career Analysis (1872–2024)

An end-to-end Exploratory Data Analysis (EDA) project examining over 150 years of international football matches, goalscoring dynamics, penalty shootouts, and a deep-dive career spotlight on Lionel Messi's competitive international record for Argentina (2006–2024).

---

## Project Overview

This repository explores three relational international football datasets using Python, Pandas, Matplotlib, and Seaborn to uncover macro-level trends across global competitions and micro-level performance evolution for Lionel Messi.

### Key Objectives
1. **Data Profiling & Quality Auditing:** Assess schema integrity, missingness, date ranges, and logical duplicate keys across all three tables.
2. **Global Match & Venue Analysis (`results.csv`):** Quantify historical match growth and the statistical impact of playing on home soil versus neutral venues.
3. **Goalscoring Dynamics (`goalscorers.csv`):** Analyze scoring volume across competitions and nations, goal timing distributions across minutes 1–90, and penalty vs. own-goal shares.
4. **Penalty Shootout Deciders (`shootouts.csv`):** Evaluate historical growth in shootouts, top-performing nations, and the win rate advantage of shooting first.
5. **Lionel Messi Career Spotlight (`2006–2024`):** Track Messi's 55 competitive international goals across tournaments, opponents, venues, match minutes, and career eras.

---

## Dataset Architecture

| Dataset | Rows | Columns | Date Coverage | Key Fields | Data Quality Notes |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`results.csv`** | 47,598 | 9 | 1872 – 2024 | `date`, `home_team`, `away_team`, `home_score`, `away_score`, `tournament`, `neutral` | Contains 20 raw logical `(date, home_team, away_team)` duplicates (17 tournament/friendly overlaps, 3 double-headers). |
| **`goalscorers.csv`** | 44,362 | 8 | 1916 – 2024 | `date`, `home_team`, `away_team`, `team`, `scorer`, `minute`, `own_goal`, `penalty` | Mapped to competitions by joining with `results.csv` on `(date, home_team, away_team)`. |
| **`shootouts.csv`** | 645 | 5 | 1967 – 2024 | `date`, `home_team`, `away_team`, `winner`, `first_shooter` | `first_shooter` is missing in 415 rows (64.34% missing; 230 rows populated). |

---

## Key Exploratory Findings

### 1. Match Results & Venue Impact (`results.csv`)
* **Historical Expansion:** International match volume grew steadily over time, peaking in the **2010s (9,752 matches)** and hitting an annual high of **1,147 matches in 2019**.
* **Home Advantage:** Teams playing on true home soil (`n = 35,048`) win **50.72%** of matches compared to **44.24%** on neutral venues (`n = 12,550`)—a **+6.48 percentage point** home win lift.

### 2. Goalscoring Patterns (`goalscorers.csv`)
* **Competition Volume:** Qualification pathways account for nearly **70%** of recorded goals, led by **FIFA World Cup qualification (22,724 goals; 51.22%)** and **UEFA Euro qualification (7,987 goals; 18.00%)**.
* **Top Scoring Nations:** **Brazil** leads all teams with **1,051 goals** (2.37% share), followed closely by **Germany (974)**, **Argentina (948)**, and **Spain (894)**.
* **Late-Half Spikes:** Goal frequency builds toward full time, peaking sharply in minutes **85'–90' (4,150 goals)** with a secondary surge in **40'–45' (2,872 goals)** due to late-game pressure and stoppage-time logging conventions.
* **Set-Piece Rates:** Penalties (**6.68%**, 2,962 goals) occur roughly **3.5x** more frequently than own goals (**1.85%**, 821 goals), with the **UEFA Nations League** showing the highest shares of both (**9.68%** penalties, **2.96%** own goals).

### 3. Penalty Shootouts (`shootouts.csv`)
* **Decade Growth:** Shootouts rose from just **1** in the 1960s to **144** in the 2000s and **151** in the 2010s (**88** recorded so far in the 2020s).
* **Most Successful Teams:** **Argentina** (15/23; **65.22%**) and **South Korea** (15/25; **60.00%**) lead all nations in shootout victories, while **South Africa** has the most appearances (**28**).
* **First-Shooter Advantage:** Across the **230** shootouts with a known first shooter, the team shooting first won **124 times (53.91%)** and lost **106 times (46.09%)**—indicating a modest advantage rather than a decisive guarantee.

### 4. Lionel Messi Career Spotlight (`2006–2024`)
* **Competitive Output:** Scored **55 competitive international goals** across 17 calendar years (**28** in World Cup qualifiers, **14** in Copa América, **13** in FIFA World Cup finals), including **3 hat-tricks** (against Panama, Ecuador, and Bolivia).
* **Scoring Breakdown:** **74.5%** (41 goals) came from open play and direct free kicks, with a median goal minute of **43'**—demonstrating balanced danger across both halves.
* **Career Evolution:** Transitioned from an open-play creator in `2006–2010` (**7 goals, 0 penalties**) to a clutch tournament leader in `2021–2024` (**18 goals, 6 penalties**, including **12** in major tournament finals).
* **Venue Split:** Scored **100%** of his **19 home-soil goals** in World Cup qualifiers, while **26 goals** came on neutral tournament grounds (13 World Cup, 13 Copa América).
* **Scope Note on Shootouts:** `shootouts.csv` records team-level shootout outcomes rather than individual penalty kickers and was therefore excluded from individual player attribution.

---

## Repository Structure

```text
├── data/
│   ├── results.csv                 # International match results (1872–2024)
│   ├── goalscorers.csv             # Goal events, minutes, penalties & own goals
│   └── shootouts.csv               # Penalty shootout outcomes & first shooters
├── notebooks/
│   └── football_messi_eda.ipynb    # Full Jupyter Notebook with cleaning & visualizations
├── presentation/
│   └── football_eda_findings.html  # 18-slide Data Analyst EDA presentation deck
└── README.md                       # Project documentation and summary of findings
```

---

## Getting Started

### Prerequisites
* Python 3.9+
* Jupyter Notebook or JupyterLab
* Required libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`

### Installation & Usage
1. Clone the repository and navigate into the project folder:
   ```bash
   git clone https://github.com/your-username/international-football-messi-eda.git
   cd international-football-messi-eda
   ```
2. Install the required Python packages:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch Jupyter Notebook and run all cells in `notebooks/football_messi_eda.ipynb`:
   ```bash
   jupyter notebook
   ```

---

## Future Work & Next Steps
* **Master Match-Level Dataset:** Merge `results.csv`, aggregated `goalscorers.csv` metrics, and `shootouts.csv` flags into a single unified modeling table.
* **Feature Engineering:** Create venue neutrality indicators, late-goal ratios (`85'–90'`), team penalty conversion tendencies, and historical shootout win rates.
* **Predictive Modeling:** Build baseline classification models to estimate international match win probabilities and tournament progression.