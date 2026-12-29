## Replication Archive of I-RAN the Numbers

This package fixes four concrete issues:

1. **Iran is not included in its own peer group.**
2. **The included script rebuilds all nine PNGs from the bundled raw data.**
3. **The main line charts show the 14 peers where data are available.**
4. **Iran and the peer median now use high-contrast colors**: Iran is blue and the peer median is orange.

## Peer definition

The benchmark cohort is defined as:

- anchor country: **Iran (IRN)**
- anchor year: **1990**
- rule: countries with 1990 HDI within **±0.020** of Iran's 1990 HDI
- **Iran itself is excluded** from the peer group
- aggregates such as World/regions are excluded

That yields 14 peers.

## Data sources

The `data/` folder contains the following datasets:

| File | Source | Indicator(s) | URL |
|------|--------|--------------|-----|
| `HDR25_Composite_indices_complete_time_series.csv` | UNDP Human Development Report 2025 | HDI, life expectancy, mean/expected years of schooling, GNI per capita (1990–2023) | https://hdr.undp.org/data-center/documentation-and-downloads |
| `WB_WDI_SP_DYN_LE00_IN_WIDEF.csv` | World Bank WDI | Life expectancy at birth (SP.DYN.LE00.IN) | https://data.worldbank.org/indicator/SP.DYN.LE00.IN |
| `WB_WDI_SH_DYN_MORT_WIDEF.csv` | World Bank WDI | Under-5 mortality rate (SH.DYN.MORT) | https://data.worldbank.org/indicator/SH.DYN.MORT |
| `WB_GS_WIDEF.csv` | World Bank Gender Statistics | Tertiary enrollment, gross (SE.TER.ENRR) | https://data.worldbank.org/indicator/SE.TER.ENRR |
| `WB_HNP_WIDEF.csv` | World Bank HNP | Maternal mortality ratio (SH.STA.MMRT) | https://data.worldbank.org/indicator/SH.STA.MMRT |

## Rebuild

From the package root:

```bash
python scripts/build_figures.py
```

What the script does:

- renders the eight numbered figures and the full-range view of Figure 3 in a temporary directory
- checks that all nine PNGs exist and can be read before replacing the corresponding files in `figs/`
- leaves unrelated files in place

## Figure list

1. `01_hdi_trajectory.png` — Iran plus all 14 peers, with peer median
2. `02_life_expectancy.png` — Iran plus all 14 peers, with peer median
3. `03_under5_mortality.png` — Iran plus all 14 peers, with peer median; restricted to 2000–2023 and scaled to the cohort 90th percentile so central variation is visible
4. `04_mean_years_schooling.png`
5. `05_expected_years_schooling.png`
6. `06_tertiary_enrollment.png` — annual median and number of reporting peers
7. `07_maternal_mortality.png`
8. `08_hdi_gain_rank.png` — peer-country bars plus Iran as a reference line

## Notes

- The maternal mortality series in the bundled HNP file runs through 2020.
- The Iranian tertiary enrollment series in the bundled GS file runs through 2020.
- Under-5 mortality is shown from **2000 onward**, and the y-axis is capped to foreground the central peer variation in Figure 3. The upper limit of 38 deaths per 1,000 live births rounds the pooled 90th percentile (37.91) up to the next even number. [Figure 3b](figs/03b_under5_full.png) shows all observations, including 19 for Gabon and 16 for South Africa above the limit.

### Reading Figure 6

Each year, 3 to 11 of the 14 peers report gross tertiary enrollment. The orange line gives each reporting peer equal weight. Gaps in the country lines indicate missing observations.

| Gross enrollment | 2010 | 2020 |
|---|---:|---:|
| Iran | 43.62% | 57.34% |
| Median of reporting peers | 34.53% (8) | 36.55% (10) |
| Median of the seven peers reporting in both years | 31.86% | 32.67% |

For the same seven peers, the difference between the two medians is 0.81 percentage points. Calculating each country's change first gives a median change of 4.64 points. Countries can change places in the ranking, so these comparisons answer different questions.
