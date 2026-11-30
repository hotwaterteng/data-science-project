# Assignment 01 · Peak House, Shrinking Household

CISC7204 Data Science and Data Visualization · Ip Soi Teng · University of Macau

How did changes in newly completed U.S. homes and average household size affect a national living-space proxy from 1987 to 2025?

![Three time-series panels showing new-home size, average household size and the living-space proxy](results/Fig1_Main_Three_Panel_Trends.png)

The proxy rose from **658.8 sq ft per person** in 1987 to **973.6** in 2015, then declined to **857.9** in 2025. The 2025 value was 30.2% above 1987 and 11.9% below 2015.

I joined 39 annual observations. For home size I averaged the quarterly median floor area of newly completed one-family units, then divided by the corresponding average household size. I checked coverage and duplicates, compared correlations in levels and changes, estimated trends on either side of the 2015 peak, and decomposed changes in the proxy. The housing series covers newly completed units and the household series covers households more broadly. The ratio is a national proxy for comparison over time. Measuring actual space occupied per person would require linked dwelling and household data.

## Inspect or reproduce

- [Executed notebook](living-space.ipynb)
- [Annual analysis table](results/processed_annual_housing_household_data.csv)
- [Period comparisons](results/key_period_comparisons.csv)

From the repository root, run:

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `living-space.ipynb` from the repository root and select **Restart Kernel and Run All Cells**. The notebook reads the source snapshots in `data/` and rebuilds figures and tables in `results/`.

Sources: [FRED COMPSFLAM1FQ](https://fred.stlouisfed.org/series/COMPSFLAM1FQ) · [U.S. Census Bureau Table HH-6](https://www.census.gov/data/tables/time-series/demo/families/households.html) · [Portfolio](https://hotwaterteng.github.io/data-science-portfolio/#assignment-01).
