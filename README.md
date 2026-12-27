# Pakistan Climate Analysis (2000–2025)

Temperature and precipitation patterns in five Pakistani cities: Karachi, Lahore, Islamabad, Quetta and Bahawalpur.

## Objectives

- Compare temperature and precipitation across the five cities
- Describe monthly seasonal patterns
- Identify unusually hot days and heavy precipitation days
- Test for long-term trends

## Data

- Source: [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)
- Dataset: ERA5 reanalysis
- Period: 1 January 2000 to 31 December 2025
- Size: 47,485 daily records (9,497 per city)

## Method

1. Collect daily data from the API and cache it as CSV files
2. Check data types, missing values and duplicates
3. Summarise the data by year and by month
4. Flag extreme days using city-specific 95th percentile thresholds
5. Estimate trends with linear regression
6. Apply a Bonferroni correction for 10 tests (alpha = 0.005)

## Key Findings

| City | Mean temperature (°C) | Mean annual precipitation (mm) | Temperature trend (°C per decade) | p-value |
|---|---|---|---|---|
| Karachi | 26.82 | 145.21 | +0.180 | 0.004 |
| Bahawalpur | 26.09 | 212.62 | +0.017 | 0.891 |
| Lahore | 24.38 | 572.97 | -0.084 | 0.451 |
| Islamabad | 22.69 | 864.74 | +0.192 | 0.130 |
| Quetta | 18.47 | 288.88 | +0.217 | 0.230 |

- Only Karachi's warming trend remained statistically significant after correction.
- All cities showed positive precipitation trends, but none was significant after correction.
- January was the coldest month in all five cities.

## How to Run

1. Install Python 3 and Jupyter (or VS Code with the Jupyter extension).
2. Open `Pakistan_Climate_Analysis.ipynb`.
3. Select **Restart & Run All**. The first cell installs the required libraries.

The first run downloads the data and pauses between cities. If the API returns error 429, run the notebook again later.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, Requests

## Limitations

- ERA5 is modelled data, not direct weather station observations.
- Each city is represented by a single location.
- 26 years is a short period for conclusions about long-term climate change.
- The results do not establish the causes of the observed changes.
