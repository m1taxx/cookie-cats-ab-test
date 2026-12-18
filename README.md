<div align="center">

# 🍪 Cookie Cats A/B Test

**Does moving the first gate from level 30 to level 40 change player retention?**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-3F51B5?style=flat&logo=python&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/m1taxx/cookie-cats-ab-test/blob/main/notebooks/cookie_cats_ab_test.ipynb)
[![Tableau Public](https://img.shields.io/badge/Tableau_Public-Interactive_dashboard-E97627?style=flat&logo=tableau&logoColor=white)](YOUR_TABLEAU_PUBLIC_LINK)

</div>

![Dashboard](tableau/screenshot/dashboard_1440x900.png)

---

## TL;DR

- **Day-7 retention is lower with `gate_40`:** 18.20% vs 19.02% (about −0.8 percentage points, roughly 4% relative). The difference stays significant after Holm correction (adjusted p = 0.0047).
- **Day-1 retention and game rounds show no significant difference** (adjusted p ≈ 0.10 for both).
- **Caveat:** a borderline Sample Ratio Mismatch (p = 0.0086) whose cause could not be established from the data.
- **Recommendation:** keep the gate at level 30. The data has no revenue, so this is a retention-only decision.

## Business question

Cookie Cats is a mobile puzzle game. At certain levels players hit a *gate* and must wait or pay to continue. Players were randomly assigned at install to a version with the first gate at **level 30** (`gate_30`, control) or **level 40** (`gate_40`, treatment). The goal is to decide which placement keeps players coming back.

## Data

[Kaggle: Mobile Games A/B Testing](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing), one row per player, 90,189 players.

| Column | Meaning |
|---|---|
| `userid` | Unique player ID |
| `version` | `gate_30` or `gate_40` |
| `sum_gamerounds` | Rounds played in the first 14 days after install |
| `retention_1` / `retention_7` | Player came back 1 / 7 days after install |

## Approach

1. **Data quality:** no duplicates or missing values; one extreme player (49,854 rounds) removed as a likely data error. Players above the IQR bound (about 11%) are kept, since they are a normal heavy tail of very engaged players.
2. **Experiment validation:** Sample Ratio Mismatch check (chi-square against a 50/50 split), plus a check that players with zero rounds do not explain the imbalance.
3. **Hypothesis tests:**
   - Retention (binary): two-proportion z-test, difference in percentage points with a 95% confidence interval.
   - Game rounds (heavy-tailed): Welch's t-test, Mann-Whitney U and bootstrap.
4. **Robustness and power:** results with and without the outlier; minimum detectable effect (MDE).
5. **Multiple testing:** Holm and Bonferroni correction across the three metrics.

## Results

| Metric | gate_30 | gate_40 | Diff | Raw p | Holm p | Verdict |
|---|---|---|---|---|---|---|
| 1-day retention | 44.82% | 44.23% | +0.59 pp | 0.0744 | 0.1018 | Not significant |
| **7-day retention** | **19.02%** | **18.20%** | **+0.82 pp** | **0.0016** | **0.0047** | **Significant** |
| Game rounds (mean) | 51.34 | 51.30 | +0.04 | 0.0509 (Mann-Whitney) | 0.1018 | Not significant |

**Experiment health**

- **SRM:** 44,700 vs 45,489 players (49.56% vs 50.44%), chi-square = 6.90, p = 0.0086. Borderline: significant at 0.01, not at 0.001. Players with zero rounds are balanced (4.33% vs 4.52%, p = 0.17), so they do not explain it.
- **Power:** the minimum detectable effect is about 0.7 pp for 7-day retention and about 0.9 pp for 1-day retention. The day-7 effect is close to what this experiment can reliably detect, and the day-1 gap (0.59 pp) is below it, so "not significant" there does not mean "no effect".

## Limitations

- Borderline SRM with an unknown cause. Results should be read with caution.
- No purchase or revenue data. A gate affects monetization as well as retention, so a business decision should also look at revenue per player.
- One experiment with no platform, country or date, so segment and novelty effects cannot be checked.

## Repository structure

```
.
├── notebooks/
│   └── cookie_cats_ab_test.ipynb      # full analysis (run all cells)
├── data/                              # tables exported for the dashboard
│   ├── players.csv                    # one row per player (rounds bucket, outlier flag)
│   ├── retention_rates.csv            # retention by version with 95% Wilson intervals
│   ├── rounds_buckets.csv             # players and retention by activity level
│   ├── ab_results.csv                 # differences, confidence intervals, raw and Holm p-values
│   ├── srm_check.csv                  # sample ratio mismatch check
│   └── power_mde.csv                  # observed difference vs minimum detectable effect
├── tableau/
│   ├── cookie_cats_ab_dashboard.twbx  # Tableau workbook
│   └── screenshot/
│       └── dashboard_1440x900.png
└── README.md
```

## How to reproduce

1. Open the notebook in Colab (badge above) or locally with Python 3.10+.
2. Install dependencies: `pip install kagglehub pandas numpy scipy statsmodels matplotlib`.
3. Run all cells. The dataset is downloaded automatically with `kagglehub`; no manual download is needed.
4. The last cell exports the dashboard tables (the CSV files in `data/`).
5. To explore the dashboard, open `tableau/cookie_cats_ab_dashboard.twbx` in Tableau Public or Tableau Desktop.

## Author

**Mykhailo Piekhtieriev**: [LinkedIn](https://linkedin.com/in/михайло-пєхтєрєв) · [Telegram](https://t.me/m1taxx)
