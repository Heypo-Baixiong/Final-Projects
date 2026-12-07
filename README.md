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

The share at exactly one inch among positive-size reports rose from 20.4% in 1996 to 30.8% in 2009, then reached 38.9% in 2010. A linear fit to 1996–2009 gives a slope of +0.61 percentage points per year (+0.47 to +0.75). At 2010, the fitted difference between the later line and the extrapolated earlier line is +11.56 points (+10.03 to +13.09). Omitting 2009 and keeping the break at 2010 gives +12.62 points (+11.31 to +13.93). A joint test of the level and slope changes gives *F*(2, 25) = 153.94, *p* < 0.001. Some forecast offices had already tried the one-inch rule, and these national data cannot isolate its effect. [Annual size distribution](results/hail_size_distribution.csv) · [Segmented estimates](results/hail_1in_segmented.csv) · [2010 break test](results/hail_1in_break_test.csv) · [NWS implementation notice](https://www.weather.gov/media/notification/pdfs/scn09-52_1_inch_hail_oper.pdf).

Poisson fits to the annual counts give the same directions as the OLS slopes above. For reports at exactly one inch, a segmented Poisson fit with the annual number of positive-size hail reports as the exposure gives a 2010 share ratio of 1.39 (95% interval 1.30 to 1.49) relative to the extrapolated earlier trend. [Poisson checks](results/hail_poisson.csv) · [OLS count trends](results/hail_trends.csv).

## How does the size cutoff affect the May–June share?

From 1996–2010 to 2011–2024, the May–June share of all weather reports changed by −2.94 percentage points (95% whole-year bootstrap interval −5.32 to −0.73). Filtering only land hail yields −1.34 points (−3.68 to +0.84) at ≥1.00 inch and −1.18 points (−3.47 to +0.94) at ≥1.25 inches. The paired difference between the estimated seasonal changes is +0.16 points (−0.08 to +0.40, higher minus lower cutoff). The direction of the remaining seasonal change is uncertain at either cutoff. At the one-inch cutoff, fixing the early hazard mix gives an estimated change of −1.59 points (−3.77 to +0.53). Tornado and lightning reports account for most of the −0.98-point contribution from *Other events*. [Seasonal comparisons](results/may_june_comparisons.csv) · [Fixed-mix comparison](results/fixed_mix_comparison.csv) · [Other event types](results/other_event_types.csv).

## Spring Gulf temperatures and large hail

The exploratory SST analysis covers 14 springs after the warning threshold changed (2011–2024). Across the 48 contiguous states and DC, the year-adjusted correlation between March–May Gulf sea-surface temperature and spring large-hail counts is 0.494 for reports (two-sided *p* = 0.086) and 0.512 for distinct episodes (*p* = 0.073). Removing one spring at a time gives ranges of 0.411–0.594 and 0.390–0.657, respectively. The five Gulf Coast states form a supplementary comparison. [Correlations by region](results/gulf_spring_hail.csv) · [All leave-one-year-out estimates](results/gulf_leave_one_out.csv).

Adding preceding-winter Niño3.4 gives national correlations of 0.497 for reports and 0.514 for episodes. With concurrent-spring Niño3.4 the estimates are 0.508 and 0.535. Gulf SST itself correlates weakly with winter and spring Niño3.4 after removing the year trend (0.066 and 0.169, respectively). These adjustments have little effect on the point estimates in this 14-year sample. [ENSO-adjusted hail correlations](results/gulf_hail_enso_check.csv) · [Gulf SST and Niño3.4](results/gulf_sst_nino34.csv).

The maps use the same county-coded hail reports of at least one inch per unit of land area and per county equivalent. An appendix documents the 2007 reporting transition, broad annual SST and damage-field completeness. [State counts and rates](results/state_large_hail_density.csv) · [Annual series](results/annual_series.csv).

## Reproducing the analysis

Use Python 3.11 or later. Install the dependencies and run the notebook cells in order from this directory.

```sh
python -m pip install jupyterlab numpy pandas scipy statsmodels xarray netCDF4 matplotlib geopandas
```

The notebook downloads missing inputs to `data/` and checks their SHA-256 hashes against the input manifest. The 29 annual Storm Events files have dated releases. The ERSSTv5 file used here extends through November 2026. NOAA updates it monthly, and the notebook flags a changed hash. Monthly anomalies use a fixed 1991–2020 baseline. The yearly series cover 1996–2024, with December assigned to the following winter. The notebook writes the result tables to `results/` and six main figures plus one appendix figure to `figures/`. All seven figures appear in the executed notebook. [Input manifest](sources.csv).
