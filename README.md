# Reporting Artifacts in U.S. Storm Events Records, 1996–2024

[Open revision 3 notebook](Extreme_Weather_Final%20Project.ipynb).

This revision focuses on the effect of reporting rules, counting units and model specification on NOAA Storm Events trends. The original main and weather-methodology-revision branches are unchanged.

## Execution status

**The notebook has been rewritten but has not been fully executed on the source files.** The repository did not contain the source data cache, and the editing environment could not download the NOAA archives. All inherited cell outputs were cleared. Do not interpret the new code as evidence that the new record-level tests have already run.

Independent checks using annual counts and rounded SST values printed in the previous revision reproduce the following broad-box partial correlations (approximate because SST was rounded to 0.001 °C):

| Specification | r | HAC p (lag 2) |
|---|---:|---:|
| Raw | 0.289 | 0.267 |
| Linear year trend | -0.638 | 0.0019 |
| Year + 2007 shift | -0.598 | 0.0007 |
| Year + 2014 shift (post hoc) | -0.351 | 0.081 |
| Year + both shifts (post hoc) | -0.347 | 0.064 |

The sign reversal persists when accounting for 2007 alone, but the estimate weakens when the exploratory 2014 indicator is included. This is specification sensitivity, not a physical negative SST effect.

The previous saved drought tables also reproduce OLS slopes of 106.48 reports/year and 102.86 distinct zone-months/year. Across those tables, 76,816 zone-months remain from 78,100 reports (1.64% reduction). Zone-months are not drought onsets.

## Changes

- Same-event-type land hail before and after applying the one-inch criterion; known-size-only baseline and 2010 segmented models.
- May–June shares for raw, standardized and no-hail samples, four period splits including two periods entirely after 2010, and category contributions that reconcile to the total.
- Separate heat and drought series, with drought zone-months used in the analysis.
- Report volume and area-normalized report density for county/zone-coded CONUS records.
- Broad SST models with 2007 and exploratory 2014 shifts; a separate March–May Gulf SST and fixed-size land-hail comparison.
- Regional SST map, standardized single-axis time series, reporting break markers and damage-field quality diagnostics instead of decadal loss estimates.
- Removed simultaneous intervals, circular bootstrap and multiple-testing machinery; retained simple descriptive OLS and approximate HAC intervals for trend and SST models.

## Run

Use a Python 3 Jupyter environment with numpy, pandas, xarray, netCDF4 (or another compatible NetCDF backend), statsmodels, matplotlib and geopandas. Run all cells from the top. Existing Storm Events files, ERSSTv5 and state GeoJSON can be placed in the data directory as specified in the notebook, or downloaded from the cited public sources. The notebook writes a file manifest and CSV tables to results_v3/ and figures to figures_v3/.

The exact land-hail comparison, corrected H2, revised Gulf/hail analysis and geographic outputs remain pending until the source data are available. Check the same-sample hail estimates before using the rounded -150 to +80 comparison in new application materials. Do not use the old mixed land/marine baseline as the exact like-for-like estimate.
