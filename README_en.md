# Urban Mobility vs. Economic Productivity in Latin America (2024)

A Python data analysis that answers a business question: **which Latin American cities should be prioritized for transport infrastructure investment?** To find out, it combines traffic congestion data for 15 cities with their GDP per capita.

> Project from the **EverPeak** case (Data Analytics bootcamp, TripleTen).

## Key Findings

- **There is no direct relationship between GDP per capita and congestion.** Mexico City has the highest congestion with a high GDP, while Montevideo, which has the highest GDP in the group, has almost no congestion.
- **Bogotá is the priority city** for transport investment: its congestion is among the top four and its GDP per capita is lower than Lima's and Buenos Aires'. São Paulo also has very high congestion, although its GDP is medium-high.
- **Anomaly detected:** Santiago's GDP per capita (2,277) is far lower than the rest and should be checked against the original source before it is used for decisions.
- **Limitation:** with 15 cities and a single year, a statistically significant correlation cannot be claimed. Extending the analysis to more years and adding variables such as population and vehicles per capita is recommended.

## Business Question and Data

| Source | Content | Size |
|---|---|---|
| TomTom Traffic Index | Congestion records by city (jam delay, live traffic index, jam length and count, travel times) | ~1,000,000 rows |
| OECD Cities | GDP per capita, unemployment, PM2.5 and population by city and year | 30 rows |

**Scope:** year 2024, 15 cities across 7 countries (Brazil, Colombia, Argentina, Peru, Mexico, Uruguay and Chile).

## Methodology

1. **Loading and exploration:** inspected structure, data types and missing values with `.info()`.
2. **Cleaning and standardization:**
   - column names converted to `snake_case`;
   - dates converted to `datetime` with `errors='coerce'`;
   - numeric columns in the economic table (GDP, unemployment, PM2.5, population) stripped of thousands separators, decimal commas and `%` symbols, then converted to `float`.
3. **Time filtering:** extracted the year with `.dt.year` and kept 2024 only, using `.copy()` so the original data stays untouched.
4. **Aggregation:** averaged each traffic indicator by city, country and year (`groupby`).
5. **Merge:** `INNER JOIN` between traffic and economy on `city` and `year`, keeping only the cities with data in both sources.
6. **Visualization:** boxplot of congestion, histogram of GDP per capita, and bar charts comparing both indicators by city.
7. **Custom metric:** `delay_por_pib` (congestion divided by GDP per capita), which ranks cities by how much congestion they have relative to their economic level.
8. **Export:** final clean dataset saved as CSV.

## Repository Structure

```
everpeak-analysis/
├── notebooks/
│   └── Ever_peak_Analysis.ipynb
├── data/
│   └── ladb_mobility_economy_2024_clean.csv
├── images/
└── README.md
```

## How to Reproduce the Analysis

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/everpeak-analysis.git
   ```
2. Install the required libraries:
   ```bash
   pip install pandas numpy seaborn matplotlib jupyter
   ```
3. Open the notebook at `notebooks/Ever_peak_Analysis.ipynb`.
4. The original files (`tomtom_traffic.csv` and `oecd_city_economy.csv`) were loaded from the course platform. To run the notebook end to end, update the `pd.read_csv()` paths to wherever you keep those files. The final CSV is already included in `data/`.

## Tools

Python · pandas · NumPy · seaborn · Matplotlib · Jupyter Notebook

## Next Steps

- Extend the analysis to more years to see trends rather than a single 2024 snapshot.
- Add population and vehicles per capita as explanatory variables.
- Validate Santiago's GDP per capita against the original source.
- Compute the correlation between congestion and economic variables with a larger sample of cities.

## Author

**Juan Fernando López Mendible**
Civil Engineer with a Master's in Environmental Engineering, transitioning into data analytics.
[LinkedIn](https://linkedin.com/in/jlopez-2a3a84243)
