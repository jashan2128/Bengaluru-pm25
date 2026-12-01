# How did PM2.5 change at 7 Bengaluru stations? (2018-22 vs 2025-26)

**Question:** How did daily PM2.5 change between 2018-22 and 2025-26 at 7 air monitoring stations in Bengaluru, and in which months?

## Short answer

- **It depends on the station.** PM2.5 fell clearly at Peenya and Bapuji Nagar, rose at Jayanagar 5th Block, and showed no clear change at Hebbal, Silk Board and Hombegowda Nagar.
- **It depends on the month.** PM2.5 was lower in 2025-26 mainly from April to July (by about 6 to 17 Âµg/mÂ³). From November to January there was no clear change, and these are the highest-pollution months (about 36 to 44 Âµg/mÂ³).
- **Rainfall did not explain the reduction well.** The correlation between monthly PM2.5 changes and rainfall changes was only 0.12, indicating a very weak positive relationship. This does not establish cause and effect.

## Data

- **Source:** OpenAQ v3 API, daily PM2.5 averages.
- **Stations (7):** BTM Layout, Peenya (CPCB); Hebbal, Bapuji Nagar, Jayanagar 5th Block, Silk Board, Hombegowda Nagar (KSPCB).
- **Two time windows only:** about Mar/Aug 2018 to Oct 2022 (old sensors), and 19 Feb 2025 to Nov 2026 (new sensors). There is **no data from Nov 2022 to Feb 2025**, so I could not study a continuous 3-year trend.
- At every station, OpenAQ lists two PM2.5 sensors, one for each window.

## What I did

1. Downloaded daily PM2.5 for both sensors at each station.
2. Cleaned the data (log below).
3. Compared the two periods using **only months present in both**, so that summer is not compared with winter.
4. Tested whether the result changes if I change my own choices (coverage cutoff 75%, 50%, none; mean vs median).

### Cleaning log

| Step | Rows |
|---|---:|
| Start (station-days, 14 sensors) | 10,915 |
| Duplicates removed | 0 |
| Missing values removed | 0 |
| Impossible values removed (negative or above 500 Âµg/mÂ³) | 12 |
| Days with under 75% hourly coverage removed | 2,878 |
| **End** | **8,025** |

My own choices (not facts): the 75% coverage cutoff, the 500 Âµg/mÂ³ cutoff, needing at least 15 days for a station-month, and leaving out 24 Mar to 31 Dec 2020 (COVID lockdown) from the comparison.

## Findings

### By station

| Station | Change in PM2.5 | Months lower (2025-26 vs 2018-22) | Reading |
|---|---|---|---|
| Peenya | -42% to -45% | 12 of 12 | Clear drop |
| Bapuji Nagar | -23% to -25% | 11 of 11 | Clear drop |
| BTM Layout | -14% to -27% | 8 of 10 | Probably a drop, size uncertain |
| Jayanagar 5th Block | +11% to +17% | 2 of 11 | Rise |
| Hebbal | +5% to +11% | 6 of 12 | No clear change |
| Silk Board | +5% to +10% | 5 of 12 | No clear change |
| Hombegowda Nagar | -2% to +1% | 7 of 12 | Flat |

The range shown is across 4 versions of my analysis (coverage cutoffs 75%, 50%, 0% with the mean, and 75% with the median). If the sign stayed the same in all four, I treat the result as steady.

![Change by station](figures/1_change_by_station.png)

### By month

| Month | Change (Âµg/mÂ³) |
|---|---:|
| Jan | +1.7 |
| Feb | -1.8 |
| Mar | -1.9 |
| Apr | -11.1 |
| May | -16.7 |
| Jun | -5.6 |
| Jul | -6.2 |
| Aug | -1.6 |
| Sep | -3.8 |
| Oct | -6.6 |
| Nov | +2.9 |
| Dec | +2.4 |

The drop is concentrated in April to July. In November to January there is no clear change. Dec and Jan each come from only 1 year of new data, so Nov (2 years) is the better winter evidence.

![Seasonal pattern](figures/2_seasonal_pattern.png)

## Limits (please read)

- **Missing years.** No data for 2023, 2024 and early 2025.
- **Possible data feed change.** All 7 new sensors start on the same day (19 Feb 2025). Seven real hardware changes on one day is unlikely, so a change in how data enters OpenAQ is possible. A change between the two periods could come from that and not from the air. I could not test this.
- **Unequal coverage.** After cleaning, the old period has usable data on about 39-50% of days, and the new period on about 62-84%.
- **Dropped data.** 26% of station-days were removed for low hourly coverage. If sensors fail more on bad-air days, the averages could be biased.
- **Few years per month in the new period.** Most months have 2 years, Dec and Jan have 1.
- **7 stations are not the whole city.** Results describe these stations only.
- **No cause tested** (traffic, industry, rules, weather), except the rainfall check below.

![Data coverage](figures/3_coverage.png)

## Rainfall check

I compared monthly PM2.5 differences with rainfall differences between the two study periods. The rainfall data showed that rainfall decreased in several months when PM2.5 also decreased.

For example:

- **May:** PM2.5 decreased by 16.7 Âµg/mÂ³ while rainfall decreased by 41.1 mm.
- **June:** PM2.5 decreased by 5.6 Âµg/mÂ³ while rainfall decreased by 67.8 mm.
- **April:** PM2.5 decreased by 11.1 Âµg/mÂ³ while rainfall decreased by 17.6 mm.

The correlation between monthly PM2.5 differences and rainfall differences was **0.12**, indicating a very weak positive relationship.

This suggests that rainfall alone does not explain the observed PM2.5 reduction. However, this comparison does not establish cause and effect or rule out other weather-related influences.

The rainfall data is a **model-based grid estimate for one point**, not measurements from local rain gauges. Therefore, it may not represent rainfall conditions across all seven monitoring stations.

![Rain vs PM2.5](figures/4_rain_vs_pm25.png)

## What I would do next

- Find PM2.5 data for 2023-24 from another source (CPCB portal) and check whether the 2025 result holds.
- Find out why all new sensors start on 19 Feb 2025.
- Add traffic data (I plan to collect travel times for fixed routes) and test whether traffic explains any of the differences between stations.

## Reproduce

1. Get a free API key at explore.openaq.org and set it as an environment variable `OPENAQ_KEY`. **Never put the key in the notebook or commit it.**
2. Run the notebook from top to bottom. Raw data is saved in `data/raw`, cleaned data in `data/clean`, charts in `figures`.
3. Python libraries: `requests`, `pandas`, `matplotlib`.

Data: OpenAQ. Analysis: Jashanpreet Singh.

