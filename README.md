# Reporting Practices and the U.S. Hail Record, 1996–2024

**Haibo Tang**

What happens to a national hail trend when the size used to verify warnings changes? This study follows 328,653 land-hail reports in NOAA’s Storm Events Database through the 2010 shift from 0.75 to 1 inch. It also examines how hail reporting affects the apparent seasonality of the broader weather archive. [Read the research report](Haibo_Tang_US_Hail_Record_1996-2024.ipynb).

## The size threshold

| Reported land-hail diameter | Annual change in reports | 95% OLS interval |
| --- | ---: | ---: |
| All sizes | −150.4 | −271.8 to −29.0 |
| ≥1.00 inch | +77.1 | +4.7 to +149.5 |
| ≥1.25 inches | +28.8 | −2.9 to +60.5 |
| ≥2.00 inches | +16.1 | +8.0 to +24.1 |

Among reports with a positive diameter, the mean annual share recorded at exactly 1.00 inch rose from 24.0% in 1996–2009 to 40.5% in 2010–2024. Records at exactly one inch account for +48.2 reports per year of the +77.1 trend. The data show a change in the sizes observers reported. Establishing how much the occurrence of hail changed would require independent observations. [Hail trends](results/hail_trends.csv) · [Annual size distribution](results/hail_size_distribution.csv) · [Changes at four common diameters](results/hail_size_changes.csv).

## How much of the May–June decline survives a common cutoff?

Comparing 1996–2010 with 2011–2024, the May–June share of all weather reports fell by an estimated 2.94 percentage points (95% whole-year bootstrap interval −5.32 to −0.73). Keeping only land hail of at least one inch while retaining all other event types gives a change of −1.34 points (−3.68 to +0.84). The difference between definitions is +1.60 points (+1.31 to +1.86). With the early hazard mix held fixed, the estimated change is −1.59 points (−3.77 to +0.53). Within the group labeled *Other events*, tornado and lightning reports account for most of its −0.98-point contribution. [Seasonal comparisons](results/may_june_comparisons.csv) · [Fixed-mix comparison](results/fixed_mix_comparison.csv) · [Other event types](results/other_event_types.csv).

## Spring Gulf temperatures and large hail

The exploratory SST analysis covers 14 springs after the warning threshold changed (2011–2024). Across the 48 contiguous states and DC, the year-adjusted correlation between March–May Gulf sea-surface temperature and spring large-hail counts is 0.494 for reports (two-sided *p* = 0.086) and 0.512 for distinct episodes (*p* = 0.073). Removing one spring at a time gives ranges of 0.411–0.594 and 0.390–0.657, respectively. The five Gulf Coast states form a supplementary comparison. [Correlations by region](results/gulf_spring_hail.csv) · [All leave-one-year-out estimates](results/gulf_leave_one_out.csv).

The maps use the same county-coded hail reports of at least one inch per unit of land area and per county equivalent. An appendix documents the 2007 reporting transition, broad annual SST and damage-field completeness. [State counts and rates](results/state_large_hail_density.csv) · [Annual series](results/annual_series.csv).

## Reproducing the analysis

Use Python 3.11 or later. Install the dependencies and run the notebook cells in order from this directory.

```sh
python -m pip install jupyterlab numpy pandas scipy statsmodels xarray netCDF4 matplotlib geopandas
```

The notebook downloads missing inputs to `data/` and checks their SHA-256 hashes against the input manifest. The 29 annual Storm Events files have dated releases. The monthly ERSSTv5 file can gain new data, and the notebook flags a changed hash. Only SST months in 1991–2024 enter the analysis. The notebook writes the result tables to `results/` and six main figures plus one appendix figure to `figures/`. All seven figures appear in the executed notebook. [Input manifest](sources.csv).
