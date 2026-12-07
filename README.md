# Reporting Practices and the U.S. Hail Record, 1996–2024

**Haibo Tang**

In 2006, NOAA recorded 56,400 local weather reports in 20,103 episodes. In 2007 it recorded 59,011 reports in 10,175 episodes. I use 1,708,370 Storm Events records to examine how NOAA counts local events, then focus on 328,653 land-hail reports to compare trends across all reported sizes and under a common one-inch cutoff. [Read the research report](Haibo_Tang_US_Hail_Record_1996-2024.ipynb).

## Findings

| Comparison | Result |
| --- | --- |
| Reports and episodes, 2007–2024 | The fitted annual change is +272 local reports and −41 recorded episodes. |
| Diameter of reported land hail, 1996–2024 | The full record declines by 150 reports per year. Reports of hail at least one inch across rise by 77 per year. Both counts use the same NOAA event type. |
| May–June share, 1996–2010 versus 2011–2024 | The decline is 2.94 percentage points using all reports and 1.34 points with the common land-hail cutoff. Giving each hazard group its early-period weight in every year still yields a decline of 1.59 points. |
| May–June share, 2011–2017 versus 2018–2024 | The common-cutoff aggregate falls by 0.62 points. Within the large-hail reports alone, the May–June share rises by 2.22 points. |

The SST comparison pairs March–May Gulf temperatures with reports of hail at least one inch across in the five states bordering the Gulf. After removing a linear trend from each series, the correlation is 0.46 for reports and 0.62 for episodes over 14 springs (2011–2024). Across the full 29-year record, the raw correlation between all reports and a broader annual SST index is 0.289. Allowing for a year trend and the 2007 reporting shift gives −0.597. Adding a second level change at 2014, a date suggested by the SST plot, gives −0.346.

The notebook also compares drought reports with distinct forecast-zone months, maps report counts per unit land area, and documents how often the property and crop damage fields contain a numeric entry. The annual totals include every location in the archive. The maps use the contiguous states and DC. [Annual series](results/annual_series.csv) · [Seasonal comparisons](results/may_june_comparisons.csv) · [State counts and densities](results/state_report_density.csv).

## Reproducing the analysis

Use Python 3.11 or later and run the cells in order from the repository directory. The following installs the Python dependencies.

```sh
python -m pip install jupyterlab numpy pandas xarray netCDF4 matplotlib geopandas
```

The notebook uses the dated NOAA files listed in the input manifest. It reads the annual Storm Events files from `data/storm_events/` and the ERSSTv5 monthly file, Census geography and Natural Earth coastlines from `data/`. It downloads missing inputs, writes tables to `results/` and saves seven figures to `figures/`. The manifest records the download URLs and SHA-256 hashes used for the displayed results. The ERSSTv5 monthly archive can gain new months. The notebook flags changed files and uses only 1991–2024 SST values. [Input manifest](sources.csv).
