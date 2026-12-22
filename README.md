# Extreme Heat and Heat-Related ER Visits in California (2005–2024)

**Lisa Truong** · San José State University

## Question
When a California county has a hotter summer than usual, do heat-related emergency department (ED) visits go up, and by how much? Is the effect larger in poorer counties or counties with more outdoor workers?

## Data
I built a county-by-year panel (58 counties × 20 years, 1,160 observations) from four public sources:

| Data | Source |
|---|---|
| Heat-related ED visits, age-adjusted rate per 100,000 (May–Sept) | Tracking California (CA HCAI hospital data) |
| Daily max/min temperature by county | NOAA nClimGrid-Daily |
| Poverty, occupation, age, health insurance | U.S. Census Bureau, ACS 5-year (Census API) |
| PM2.5 annual average | Tracking California (U.S. EPA monitors) |

Data work included stacking 35 yearly exports, downloading 100 monthly NOAA files, removing 2,320 placeholder records coded −999.99, standardizing county names across sources, pulling ACS tables through the Census API, and validating every merge for duplicate keys.

## Method
Two-way fixed effects regression with county and year fixed effects and standard errors clustered by county:

`ER_rate = β1·HotDays + β2·(HotDays × Poverty) + β3·(HotDays × OutdoorWork) + controls + county FE + year FE`

`HotDays` = number of summer days with a maximum temperature ≥ 95°F. Controls: PM2.5, % age 65+, % uninsured.

## Key Results
| Model | Effect of 1 extra day ≥ 95°F (ED visits per 100,000) | p-value |
|---|---|---|
| Pooled OLS | 0.35 | < 0.01 |
| **Two-way fixed effects (main)** | **0.18** | **0.01** |
| + interactions | 0.14 | 0.09 |
| + interactions + controls (2012–2024 subsample) | 0.11 | 0.18 |

- Each additional hot day raises heat-related ED visits by about **0.18 per 100,000 residents**. Ten extra hot days ≈ **8% of the average rate**.
- The pooled estimate is about twice the fixed effects estimate, showing that comparing hot and cool counties directly overstates the effect of heat.
- No significant difference in the heat effect by county poverty or outdoor-work share.
- Adding PM2.5 (wildfire smoke) and the other controls does not reduce the heat estimate (0.087 → 0.108 on the same sample).
- **Robustness:** positive in all 10 checks and significant in 8 (alternative thresholds, average temperature, hot nights, excluding COVID years, Los Angeles, or Imperial County, ICD-10 years only, log outcome).

## Files
| File | Description |
|---|---|
| `CA_Heat_ER_Visits.ipynb` | Full analysis: data construction, figures, regressions, robustness, discussion |
| `data/raw/er_data.zip` | 20 yearly Tracking California exports of heat-related ED visit rates (2005–2024) |
| `data/raw/pm25_data.zip` | 15 yearly Tracking California exports of PM2.5 annual average (2010–2024) |
| `data/raw/pm25_pctdays.zip` | PM2.5 % of days above standard (downloaded but not used in the analysis) |
| `data/processed/` | Cleaned files created by the notebook: daily temperatures, ACS controls, ED panel, final analysis panel |

To rerun from the raw files, unzip `er_data.zip` and `pm25_data.zip` into `heat_er_project/er_data/` and `heat_er_project/pm25_data/` in Google Drive.

## Reproducing
1. Open the notebook in Google Colab.
2. Create `heat_er_project/er_data/` and `heat_er_project/pm25_data/` in Google Drive with the Tracking California exports (or unzip the files in `data/raw/`).
3. Add a free Census API key to Colab Secrets as `CENSUS_KEY`.
4. Run all cells. NOAA data are downloaded automatically.

## Limitations
Counties with fewer than 12 cases are suppressed by the data provider (small rural counties are under-represented); data are annual; heat-coded visits undercount the full health burden of heat; PM2.5 is an annual monitor-based measure with incomplete coverage. See Section 9 of the notebook.

## Tools
Python (pandas, statsmodels, matplotlib), SQL (sqlite3), Census API, Google Colab
