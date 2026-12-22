# After the Surge: how 32 health systems absorbed the pandemic shock

A four-page Power BI report on capacity, recovery and workforce strain across 32 countries, 2018 to 2024.
Built for the 10Alytics Global Hackathon 2026, Track 1: Health (Matched Team 339).

> **Synthetic data.** The dataset was simulated for the challenge. Country names and reference attributes are real, but every performance, workforce and spending figure is simulated. Do not cite these numbers as real-world evidence.

[Read the full case study](https://deleisofficial.github.io/health-system-recovery.html)

![Page 1: acute care](images/health-page1-acute-care.png)

## Business question

A regional health authority board asked: how did health systems absorb the pandemic shock, and which of them recovered?

## Data

| Table | Grain | Rows |
| --- | --- | --- |
| `country` | One row per country | 32 |
| `date` | One row per quarter | 28 |
| `health_system` | One row per fictional region | 212 |
| `health_performance` | Region per quarter | 5,936 |
| `workforce` | Region per survey year | 1,484 |

The tables form a star schema. Both fact tables link to `country`, `date` and `health_system`. The relationship from `health_system` to `country` is inactive, to avoid an ambiguous filter path.

## Tools

Power BI (data model, measures, slicers synced across pages), population-weighted roll-ups from region to country, group and year.

## Report pages

| Page | What it shows |
| --- | --- |
| 1. Acute care | ICU occupancy by pandemic phase, ED 4-hour performance by quarter, respiratory illness |
| 2. Elective backlog | Wait times by country (2019 vs 2021), Germany and the Nordics, UK vs EU members |
| 3. Spending and workforce | Health spend per person, burnout, vacancy rates, vacancy vs burnout |
| 4. Disease trends | Recorded cardiovascular disease, diabetes and cancer trends |

## Key findings

1. **ICU occupancy rose 9.7 points** (69.4% to 79.1%) in the acute phase, and all 32 countries rose.
2. **ED 4-hour performance bottomed at 57.4%** in 2022 Q2. It was 66.3% in 2024 Q4, against 77.7% in 2019.
3. **UK elective waits rose 98%**, from 7.8 to 15.4 weeks since 2019, the largest rise of the 32 countries. Germany and the Nordics recovered by late 2022.
4. **UK staff vacancy rate is 62% higher** than the EU-member average (12.8% vs 7.9%). Burnout tracks vacancies (r = 0.58, 1,484 region-years).
5. **UK health spend per person is 5.4% lower** than the EU-member average ($4,758 vs $5,029, population-weighted).

Not everything moved: beds per 1,000, length of stay and 30-day readmission barely changed across the phases.

## Recommendations

1. Prioritise elective capacity where waits are still far above 2019.
2. Treat staff vacancies as a retention problem.
3. Plan ICU and ED capacity for the next shock.

These are associations, not proven causes. The data cannot show what Germany and the Nordics did differently, or that vacancies cause burnout.

## Method notes

- Regional values are weighted by region population.
- "EU" means the 10 EU member countries in the data, pooled and population-weighted. A simple average of those 10 countries would give a UK spend gap of -14.2% instead of -5.4%, so the averaging method matters.
- Pandemic phases: Pre 2018 Q1 to 2020 Q1; Acute 2020 Q2 to 2021 Q3; Recovery 2021 Q4 to 2022 Q4; Post 2023 Q1 to 2024 Q4.
- Elective wait is a weighted average of regional medians, so it is an approximation.
- Cardiovascular, cancer and mortality are crude all-age rates. Diabetes is age-adjusted.
- The dataset has no direct waste, supply or environmental columns, so efficiency is shown through proxies such as length of stay and readmission.

## Files

```
.
├── README.md
├── images/                 report page screenshots
└── health-system-report.pbix   (add your Power BI file here)
```

## Author

Ayodele Chimunda ·
[LinkedIn](https://www.linkedin.com/in/ayodele-chimunda/) ·
[Portfolio](https://deleisofficial.github.io)
