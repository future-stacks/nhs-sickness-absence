# NHS staff sickness absence: trends, groups and unusual months

An analysis of NHS England staff sickness absence from April 2009 to August 2026, looking at the national trend, differences between regions and staff groups, seasonality, and unusually high months for individual organisations measured against their own baseline. Built with Python, pandas and matplotlib.

## Data

**NHS Sickness Absence Rates, August 2026** (NHS England, published 26 November 2026), Monthly Tables (XLSX). Rates cover NHS staff on the Electronic Staff Record. See the publication page for licence terms. The data is not included in this repo; download the Monthly Tables file into `data/raw/`.

- **Table 1:** rate by NHS England region, monthly, April 2009 to August 2026 (209 months, no gaps or missing values)
- **Table 2:** rate by staff group, monthly, January 2017 to August 2026
- **Table 4:** rate by organisation, monthly, April 2013 to August 2026

The rate is sickness absence days (including non-working days) divided by days available, as defined by NHS England.

**Data quality handling**
- The monthly CSV files are single-month snapshots, so the historical series came from the published tables.
- Some month headers contained line breaks and were normalised before parsing.
- In Table 4, 35,201 cells were `.`, which NHS England uses where an organisation had fewer than 330 FTE days available (suppressed for data protection). These were treated as missing, never as zero. 7 organisations were suppressed in every month.
- Region and ICS summary rows ("All organisations") were removed from the organisation analysis.
- Table 2's "All staff groups" figures match Table 1's England figures, a consistency check across tables.

## Findings

**1. Absence has not returned to pre-pandemic levels and is rising again.**
From 2010 to 2019 the 12-month average stayed between about 4.1% and 4.3%. It peaked during the pandemic (highest month: January 2022, 6.72%). The latest 12 months average 5.41%, against 4.36% in 2019: 1.05 points higher, about 24% more. Absence is also seasonal: before the pandemic, January averaged 4.68% and May 3.89%, so winter peaks are predictable enough to plan for.

![Trend](reports/figures/trend_england.png)

**2. Support-to-clinical staff and northern regions have the highest absence.**

| Staff group | 2019 | Latest 12 months | Change |
|---|---|---|---|
| Support to clinical staff | 5.90% | 7.09% | +1.19 |
| NHS infrastructure support | 3.96% | 4.80% | +0.83 |
| Professionally qualified clinical staff | 3.64% | 4.73% | +1.09 |

Support-to-clinical staff have about 1.5 times the absence rate of professionally qualified clinical staff, and the largest rise since 2019. By region, the North West (6.21%), North East and Yorkshire (5.93%) and Midlands (5.80%) are highest, and the South East (4.77%) and London (4.87%) lowest. This ranking is unchanged since 2019, and every region has risen, by between 0.75 and 1.23 points.

**3. Unusual months cluster in the pandemic; repeat flags outside it are mostly in small organisations.**
Each organisation's monthly rate was compared with England's rate that month (removing national seasonality and pandemic waves), then scored against that organisation's own typical level using a robust z-score (median and MAD). A month was flagged if z > 3.5 **and** it was at least 1 point above the organisation's normal level. Organisations with fewer than 24 months of data were excluded.

- 533 organisations assessed; 459 months flagged (under 1%) across 170 organisations.
- 56.2% of flags fall in 2020 to 2022. The largest were London and South East hospital trusts in April 2020, the first COVID-19 wave. There were no flags in 2023.
- 25 organisations had 3 or more flags outside 2020 to 2022, mostly small commissioning bodies, where a few long absences can move the rate. Named results are in the notebook rather than this README, because flags without context can read as judgements on individual organisations.

## Limitations

- The tables give rates only, not staff numbers, so results cannot be weighted or filtered by organisation size, and small organisations look more volatile.
- NHS England notes that lower rates can also indicate under-reporting, so a low rate is