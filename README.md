<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo_light.png">
  <img src="assets/logo.png" alt="Pawnder" width="480">
</picture>

# Rabies in ASEAN

### *Where do people die of rabies most often, and is it getting worse?*

**A Data Science Explorer project for Pawnder, the community app for reporting, rescuing and adopting stray animals**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white&labelColor=555555)
![pandas](https://img.shields.io/badge/pandas-NumPy_%7C_Matplotlib-150458?logo=pandas&logoColor=white&labelColor=555555)
![API](https://img.shields.io/badge/Data-OWID_Chart_API-C4531F?labelColor=555555)
![WHO](https://img.shields.io/badge/Source-WHO_GHO-0093D5?labelColor=555555)
![SDG 3](https://img.shields.io/badge/SDG_3-Target_3.3-4C9F38?labelColor=555555)

[Summary](#summary) · [Research questions](#problem-statement-and-objectives) · [Dataset](#dataset) · [Methodology](#methodology) · [Findings](#findings) · [Recommendations](#recommendations-for-pawnder) · [How to run](#how-to-run) · [Team](#team)

</div>

---

| | |
|---|---|
| **Project** | Data Science final project, integrated into a fork of the 3rd-year app **Pawnder** (the full app is included in this repository) |
| **Team** | `Iloiza Jhane C. Cantos`, `Justine A. Pagdonsolan`, `Jaesel S. Pontilla` |
| **Course** | CS 414 & CS 412 · CS-4102 |
| **Instructor** | Dr. Francis Jesmar P. Montalbo |
| **Data** | WHO *Reported number of human rabies deaths*, 2010–2024, through the Our World in Data Chart API |
| **Video** | [Watch the presentation]([video link]) |
| **Original app** | [deynblip/IT331_FinalProject_Pawnder](https://github.com/deynblip/IT331_FinalProject_Pawnder) |
| **Our fork** | [cantos-iloiza/CS414-CS412-PROJECT-CS4102](https://github.com/cantos-iloiza/CS414-CS412-PROJECT-CS4102) |
---

## Summary

Pawnder users spot, feed and rescue stray animals, so they are among the people most likely to be bitten. Rabies spreads mainly through dog bites and is almost always fatal once symptoms start, yet it can be prevented.

We studied **reported human rabies deaths in the 10 ASEAN countries from 2010 to 2024**, with a focus on the Philippines. The data comes from the World Health Organization and is downloaded through the **Our World in Data (OWID) Chart API** each time the scripts run.

**Key findings:**

1. **2024 was the worst year on record:** the Philippines reported **425** deaths, the highest from 2010 to 2024.
2. **The burden is rising:** deaths rose **42%** from 299 in 2010, and the 2023–2024 average (**412.5**) is **63%** above the 2010–2022 average (**254**).
3. **The Philippines carries most of ASEAN's burden:** from 2019 to 2023 it reported **1,508 of 2,738** deaths (**55%**), **3.4 times** Indonesia, the next country.
4. **It is not just a big-country effect:** per million people, the Philippines is still the highest at **2.67** a year. Indonesia, second in total deaths, is sixth (**0.33**).
5. **Elimination is possible:** Brunei and Singapore reported **zero** deaths in every year with data.

**What we did with it:** the results feed the **Insights** screen inside Pawnder, so users see the real rabies risk in an app they already use. No new app was built.

---

## Background: the Pawnder app

**Pawnder** is a Flutter and Supabase Android app made by the 3rd-year team for IT 331. It lets community members **report stray, injured or trapped animals**, **see nearby reports on a map**, **respond to rescues** and **find pets for adoption**.

Pawnder's users are the people who walk up to stray dogs and cats. The app had no information about the health risks of doing that, so this project adds one: how common rabies deaths are in the Philippines and the region.

---

## Problem Statement and Objectives

**Problem.** Rabies kills people in the Philippines every year, and the people who handle strays face the highest risk. Rabies data exists, but it sits in WHO tables that ordinary users never see.

**Research questions**

1. How has the rabies burden in the Philippines changed from 2010 to 2024?
2. How does the Philippines compare with other ASEAN countries, in total deaths and per million people?
3. Does population size explain the differences between countries?

**Objectives**

- Use a public, reusable **API** dataset relevant to Pawnder.
- Build repeatable scripts that collect, clean and explore the data (**EDA**).
- Turn the findings into something Pawnder users can see, and suggestions for the app team.

**Related goal:** UN **SDG 3: Good Health and Well-being**, Target 3.3, which includes ending neglected tropical diseases such as rabies.

---

## Dataset

### Source

| Data | From | API request |
|---|---|---|
| Reported human rabies deaths, 2010–2024 | WHO Global Health Observatory | `https://ourworldindata.org/grapher/reported-rabies-deaths.csv?v=1&csvType=full&useColumnShortNames=false` |
| Population (for per-million rates and correlation) | UN World Population Prospects 2024 | `https://ourworldindata.org/grapher/population.csv?v=1&csvType=full&useColumnShortNames=false` |

**Why this dataset fits**

- **Relevant to the app:** Pawnder users handle stray animals, the main source of rabies.
- **Reusable:** the same request returns updated data when WHO publishes new figures, and changing the country list reuses the code for another region.
- **Official:** the figures are WHO's own reported counts.

### What we kept

| Item | Value |
|---|---|
| Countries | 10 ASEAN members |
| Years | 2010–2024 |
| Rabies rows | 111 country-years |
| Population rows | 140 (10 countries × 2010–2023) |
| Complete countries | 4 of 10 (Myanmar, Philippines, Thailand, Vietnam) have every year |
| Rabies-free | Brunei and Singapore |
| Suspect values | Myanmar 2017 (6) and Vietnam 2024 (0): kept, but left out of statistics and trends |

Missing years stay as gaps and are never filled with 0. Population data ends in 2023, so 2024 is left out of the per-million figures and the correlation.

License: WHO data under CC BY-NC-SA 4.0. Details: [`data_science/data/raw/readme.md`](data_science/data/raw/readme.md).

---

## Methodology

### Pipeline

```
OWID Chart API --> 1. Collect --> 2. Clean --> 3. Explore (EDA) --> 4. Visualise --> 5. Export to Pawnder
```

1. **Collect** (`clean_data.py`): download both datasets from the API. If the request fails or the columns look wrong, use the saved copy.
2. **Clean** (`clean_data.py`): keep the 10 ASEAN countries and 2010–2024, check for missing values and duplicates, and flag suspect values.
3. **Explore** (`explore.py`): data overview, descriptive statistics, distribution, trends, ranking and correlation.
4. **Visualise** (`explore.py`): six charts saved to `data_science/figures/`.
5. **Export** (`export_insights.py`): write `assets/insights.json`, which the Pawnder **Insights** screen reads.

### Measures

| Measure | Formula | Meaning |
|---|---|---|
| Median | middle value of a country's yearly deaths | A typical year, not distorted by one bad year |
| Change (%) | (2024 deaths − 2010 deaths) ÷ 2010 deaths × 100 | How much the burden grew |
| Share (%) | country deaths ÷ ASEAN deaths × 100 (2019–2023) | Each country's part of the regional burden |
| Deaths per million | total deaths ÷ total population over the years × 1,000,000 | Fair comparison between big and small countries |
| Outlier | a year more than 1.5 × IQR outside the middle half | An unusually high or low year |
| Pearson r | correlation of population and deaths, per country-year | Whether bigger countries simply report more |

**Why 2019–2023 for comparisons:** it is the most recent 5-year window in which all 8 countries that still have rabies have complete data. 2024 is missing for Laos and Vietnam.

---

## Findings

Charts are in [`data_science/figures/`](data_science/figures/).

### Finding 1: The Philippines had its worst year in 2024

![Reported rabies deaths in the Philippines, 2010–2024](data_science/figures/ph_deaths_trend.png)

Deaths rose **42%**, from **299** in 2010 to **425** in 2024. They stayed around an average of **254** a year from 2010 to 2022, then jumped to **400** in 2023 and **425** in 2024.

### Finding 2: The Philippines has the highest typical year

![Box plot of yearly reported deaths per country](data_science/figures/deaths_distribution.png)

The Philippines' median is **261** deaths a year, **2.6 times** Indonesia's (**101**). Its lowest year (**205**) is higher than every other country's years except Myanmar's two worst (215 and 242). It was the highest in ASEAN every year except 2011, when Myanmar reported 242 against its 229.

### Finding 3: The Philippines carries over half of ASEAN's deaths

![Total reported deaths by ASEAN country, 2019–2023](data_science/figures/asean_ranking.png)

From 2019 to 2023 the Philippines reported **1,508 of 2,738** deaths (**55%**). Indonesia (450) and Vietnam (377) follow, and the top three make up **85%**. Brunei and Singapore reported **zero**.

### Finding 4: Per person, the Philippines is still the highest

![Reported deaths per million people per year, 2019–2023](data_science/figures/asean_per_million.png)

| Country | Deaths per million per year |
|---|---|
| Philippines | **2.67** |
| Laos | 1.50 |
| Myanmar | 0.94 |
| Vietnam | 0.76 |
| Malaysia | 0.36 |
| Indonesia | 0.33 |
| Cambodia | 0.19 |
| Thailand | 0.05 |

Indonesia drops from second to sixth once population is taken into account.

### Finding 5: Population size explains only part of it

![Population vs reported deaths](data_science/figures/population_vs_deaths.png)

Across **90** country-years, Pearson **r = 0.41**, a moderate positive relationship. Without the Philippines it is **0.39**. Bigger countries do not simply report more deaths, so other factors such as dog vaccination, access to post-exposure shots and reporting quality also matter. Correlation is not causation.

### Full results

**Descriptive statistics** (yearly reported deaths, suspect values and rabies-free countries left out)

| Country | Years | Mean | Median | Std | Min | Max |
|---|---|---|---|---|---|---|
| Philippines | 15 | 274.9 | 261.0 | 67.5 | 205 | 425 |
| Indonesia | 6 | 95.3 | 101.0 | 38.9 | 40 | 146 |
| Vietnam | 14 | 85.0 | 81.5 | 14.4 | 66 | 110 |
| Myanmar | 14 | 107.3 | 76.5 | 68.8 | 20 | 242 |
| Malaysia | 10 | 8.6 | 8.5 | 6.4 | 0 | 21 |
| Laos | 12 | 7.6 | 5.5 | 5.6 | 2 | 20 |
| Thailand | 15 | 7.3 | 5.0 | 4.9 | 3 | 18 |
| Cambodia | 10 | 4.2 | 4.0 | 2.7 | 1 | 9 |

Vietnam is the steadiest relative to its average (standard deviation = 17% of the mean); Malaysia varies the most (75%). Three years lie outside the whiskers: Malaysia 2023 (21), Philippines 2024 (425) and Thailand 2018 (18). They are reported values and are kept.

**Philippines by year**

| 2010 | 2011 | 2012 | 2013 | 2014 | 2015 | 2016 | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 299 | 229 | 213 | 205 | 236 | 217 | 209 | 261 | 321 | 307 | 235 | 282 | 284 | 400 | 425 |

**Every ASEAN country by year**

![One chart per ASEAN country, with gaps marked](data_science/figures/asean_trends.png)

---

## Recommendations for Pawnder

| # | Suggestion | Based on | What it does |
|---|---|---|---|
| 1 | **Show the risk where strays are reported** | Findings 1 to 4 | The **Insights** screen (already added) shows the headline findings, each country's trend and the ASEAN ranking, with a Total / Per million switch. |
| 2 | **Refresh after each WHO update** | Reusable API | Rerun the 3 scripts and rebuild the app. WHO's next update is expected on **22 May 2027**. |
| 3 | **Pair the numbers with bite safety** | Findings 1 and 4 | Remind users to wash a bite and get post-exposure shots right away. Rabies is preventable if treated in time. |

### How the findings reach the app

```
explore.py findings --> export_insights.py --> assets/insights.json --> Pawnder Insights screen
```

No number on the Insights screen is typed by hand. Every value comes from the scripts, so the screen stays correct after a rerun.

---

## Reusing the API and Method

**Request**

```
GET https://ourworldindata.org/grapher/reported-rabies-deaths.csv?v=1&csvType=full&useColumnShortNames=false
```

**Response** (CSV, shortened to the columns we use)

```csv
Entity,Code,Year,Reported number of human rabies deaths
Philippines,PHL,2024,425
```

**To reuse it:**

- **Another region:** change the country list in `clean_data.py`.
- **Another indicator:** change the chart name in the URL (for example `population`).
- **New WHO data:** run the scripts again; nothing else changes.

---

## How to Run

Needs **Python 3** with `pandas`, `numpy` and `matplotlib`.

```bash
git clone https://github.com/PontillaJaesel/Pawnder-Rabies-ASEAN-DataScience.git
cd Pawnder-Rabies-ASEAN-DataScience
pip install pandas numpy matplotlib

python data_science/clean_data.py        # 1. download (or use saved copy), keep ASEAN, clean
python data_science/explore.py           # 2. print the EDA and findings, draw the charts
python data_science/export_insights.py   # 3. write assets/insights.json for the Insights screen
```

To skip the download and use the saved CSVs: `python data_science/clean_data.py --offline`

New results may differ slightly when WHO adds or corrects figures.

### Running the Pawnder app (with the Insights screen)

The full app is included in this repository. Its setup, features and backend are documented in [`PAWNDER_APP.md`](PAWNDER_APP.md).

```bash
flutter pub get
flutter run
```

Open the side drawer and choose **Insights** to see the results of this project inside the app.

---

## Output Files and Data Dictionary

**`data_science/data/clean/rabies_deaths_clean.csv`**: one row per country-year (111 rows)

| Column | Description |
|---|---|
| `country` | ASEAN country |
| `code` | ISO 3-letter country code |
| `year` | Year (2010–2024) |
| `deaths` | Reported human rabies deaths |
| `suspect` | `True` if the value looks like a reporting error |

**`data_science/figures/summary_stats.csv`**: the descriptive statistics table above.

**`assets/insights.json`**: the data the Pawnder Insights screen reads (headlines, countries, ranking, notes).

---

## Limitations

- **Reported deaths only.** Many rabies deaths are never reported, so the real numbers are likely higher.
- **Gaps in the data.** Only 4 of 10 countries have every year; Indonesia has only 6.
- **Suspect values.** Myanmar 2017 (6) and Vietnam 2024 (0) look like reporting errors and are left out of trends.
- **Population ends in 2023,** so 2024 has no per-million figure.
- **Correlation is not causation.** The data cannot show why deaths rose.
- **Country level only.** The data does not show provinces or cities, so it cannot point to where in the Philippines the risk is highest.

---

## Project Structure

```
Pawnder-Rabies-ASEAN-DataScience/
├── README.md                     # this documentation (data science project)
├── PAWNDER_APP.md                # the Pawnder app's own documentation
├── data_science/
│   ├── clean_data.py             # downloads the WHO data (OWID Chart API) and cleans it for ASEAN
│   ├── rabies_analysis.py        # shared calculations used by the next two scripts
│   ├── explore.py                # EDA, findings and charts
│   ├── export_insights.py        # writes assets/insights.json
│   ├── data/raw/                 # downloaded CSVs and metadata (also the offline fallback)
│   ├── data/clean/               # cleaned ASEAN data
│   └── figures/                  # charts (PNG) and summary_stats.csv
├── assets/
│   ├── logo.png, logo_light.png  # Pawnder logo
│   └── insights.json             # output read by the Insights screen
├── lib/                          # Pawnder app (Flutter), including the Insights screen
├── android/                      # Android project
├── supabase/                     # Pawnder backend (database migrations, functions, scripts)
└── test/                         # app tests
```

---

## Team

- Cantos, Iloiza Jhane C.
- Pagdonsolan, Justine A.
- Pontilla, Jaesel S.

**Instructor:** Dr. Francis Jesmar P. Montalbo

---

## References

- Our World in Data. (2026). *Population* [Chart Data API]. Data: HYDE (2023); Gapminder (2022); UN WPP (2024), with major processing by Our World in Data. https://ourworldindata.org/grapher/population
- Our World in Data. (2026). *Reported deaths from rabies* [Chart Data API]. https://ourworldindata.org/grapher/reported-rabies-deaths
- United Nations. (n.d.). *Goal 3: Ensure healthy lives and promote well-being for all at all ages.* https://sdgs.un.org/goals/goal3
- United Nations, Department of Economic and Social Affairs, Population Division. (2024). *World Population Prospects 2024.* https://population.un.org/wpp/
- World Health Organization. (2026). *Global Health Observatory data repository: Reported number of human rabies deaths.* https://www.who.int/data/gho
- Aniñon, S. M. B., Banaag, A. A. P., & Cura, D. M. J. (2026). *Pawnder* [Source code]. https://github.com/deynblip/IT331_FinalProject_Pawnder
- ASEAN Foundation. *ASEAN Data Science Explorers Regional Finals 2021* (presentation format reference). https://www.youtube.com/watch?v=q91e75WxGD4

---

## Acknowledgments

Thanks to the 3rd-year **Pawnder** team (Group 2, IT 331) for the app and for coordinating the integration: `Shanea May B. Aniñon`, `Ace Angela P. Banaag` and `Dane Mercy J. Cura`, with their course facilitator Mr. Maurice Oliver Dela Cruz.
