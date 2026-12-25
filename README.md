# Did floods grow as the watershed urbanized? Crabtree Creek, North Carolina

**Question:** Crabtree Creek drains Morrisville, Cary and part of Raleigh, one of the fast-growing parts of North Carolina. Have its yearly floods become larger as the land was developed, compared with a nearby rural river?

**Short answer:** Developed land in the Crabtree Creek watershed rose from 48% to 75% between 1991 and 2023, but its annual flood peaks show **no statistically clear increase**. The rural comparison, Flat River, shows no change either.

![Developed land and annual flood peaks](figures/urbanization_and_floods.png)

> Author: Anjan Gaire Sharma, B.E. Civil Engineering (Pulchowk Campus, IOE)

## Results

**1. The urban watershed kept urbanizing, and the rural one stayed rural.**

| Developed land (% of watershed) | 1985 | 1991 | 1999 | 2007 | 2015 | 2023 |
|---|---|---|---|---|---|---|
| Crabtree Creek (urban) | 41.9 | 47.6 | 59.9 | 67.8 | 71.1 | 74.9 |
| Flat River (rural) | 8.6 | 9.1 | 9.7 | 10.6 | 11.1 | 11.7 |

**2. No significant trend in annual peaks** (34 water years, 1991–2025 without 2009).

| Series | Change per year (Theil–Sen) | Kendall's tau | p |
|---|---|---|---|
| Crabtree Creek | +26 ft³/s | +0.16 | 0.20 |
| Flat River | −7 ft³/s | −0.01 | 0.93 |
| Crabtree ÷ Flat (removes shared weather) | +0.004 | +0.10 | 0.42 |

**3. No clear change in flood size between the two halves of the record** (17 years each).

| Creek | Return period | 1991–2007 (ft³/s) | 2008–2025 (ft³/s) | Change | 90% range |
|---|---|---|---|---|---|
| Crabtree Creek | 2-year | 3,278 | 3,701 | +13% | −13% to +44% |
| Crabtree Creek | 10-year | 7,317 | 5,995 | −18% | −48% to +34% |
| Flat River | 2-year | 7,735 | 7,256 | −6% | −35% to +45% |
| Flat River | 10-year | 17,738 | 15,915 | −10% | −42% to +50% |

Every range includes zero.

## What this does and does not show

The result does not mean urbanization had no effect. Possible reasons why no clear increase appears:

- **Much of the development came first.** The watershed was already 48% developed when the continuous record began, so there is no pre-urban baseline.
- **Upstream flood-control dams.** USGS notes that flow at an upstream Crabtree Creek gauge is [regulated by flood-control dams](https://pubs.usgs.gov/wdr/wdr-nc-02/Pdf/0208726005.2002.sw.pdf). They may hold back some of the added runoff.
- **A short, noisy record.** Floods vary so much from year to year that 34 years can hide a moderate change.

The typical (2-year) flood on Crabtree Creek leans upward while the 10-year flood does not. That is the pattern expected if urbanization mainly affects smaller floods, but it is within the range of chance here, so it is a question for further work and not a finding.

## Data

| Data | Source |
|---|---|
| Annual peak flows, gauges 02087324 (Crabtree Creek at US 1, 121 mi²) and 02085500 (Flat River at Bahama, 149 mi²) | USGS Water Data API, with the `dataretrieval` Python package |
| Watershed boundaries | USGS NLDI |
| Land cover, 30 m, yearly | USGS Annual NLCD, through the Earth Engine community catalog |

## Method

1. Download annual peaks for both gauges and keep the water years they share. Crabtree's isolated 1973 flood, recorded before continuous gauging began in 1990, is left out because keeping it would bias the trend.
2. Test for trends with the Mann–Kendall test and estimate the slope with the Theil–Sen method, which one extreme year barely affects.
3. Fit a log-Pearson Type III distribution to each half of the record by the method of moments. The 90% ranges come from 2,000 bootstrap resamples.
4. Measure developed land (NLCD classes 21–24) in each watershed in Google Earth Engine.

## Limitations

- The log-Pearson III fit is simplified: it does not use the regional skew or outlier methods of Bulletin 17C, the US federal guideline.
- With 17 years in each half, the 10-year flood estimates are very uncertain.
- NLCD "developed" includes lawns and parks as well as pavement, so it is not the same as impervious area.
- One rural river is a small comparison, and the two watersheds may differ in soils and geology.
- Only the largest flood of each year is studied, not how often smaller floods occur or how quickly water rises.

## Next steps

- Count all floods above a threshold (peaks over threshold), where an urban effect should be easier to detect.
- Add more urban and rural gauges.
- Account for rainfall directly.

## Repository

```
notebooks/01_get_peaks.ipynb   the full analysis
gee/developed_land.js          developed land by watershed (Google Earth Engine)
data/                          tables behind the results
figures/                       charts
environment.yml                Python packages
```

To run it: `conda env create -f environment.yml`, `conda activate streams`, then open the notebook in JupyterLab.
