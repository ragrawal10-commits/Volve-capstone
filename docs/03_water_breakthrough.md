# Part 3: Water Breakthrough and Water-Cut Forecasting

**Notebook:** [notebooks/03_water_breakthrough.ipynb](../notebooks/03_water_breakthrough.ipynb) · [Back to project README](../README.md)

## Goal
Volve was kept at pressure by water injection (F-4, F-5). Once the injected water reaches a producer (**water breakthrough**), the
well's **water cut**, water ÷ (water + oil), rises until the well is no longer economic (here taken as **95% water cut**). This part
answers three questions:
1. When did water break through in each well, and after how much oil?
2. How accurately can each well's water cut be forecast **12 months ahead**?
3. When will each well reach the 95% economic limit?

## Data and cleaning
- Daily Production Data: 5 producers (F-12, F-14, F-11, F-15 D, F-1 C) plus injection records from F-4 and F-5.
- No duplicate rows or (date, well) keys, and no missing oil or water volumes. **4 negative volumes** were clipped to 0.
- Water cut is computed from **monthly volumes**, because daily values are noisy. Months with < 3 producing days or no liquid were removed:
  **305 → 290 well-months**.

## Exploratory findings

| Well | First production | Breakthrough (>5%, sustained) | Months dry | Share of the well's oil produced dry |
|---|---|---|---|---|
| F-12 | 2008-02 | 2009-09 | 19 | 50% |
| F-14 | 2008-07 | 2009-05 | 10 | 28% |
| F-11 | 2013-07 | 2013-08 | 1 | 3% |
| F-15 D | 2014-01 | 2015-01 | 11 | 50% |
| F-1 C | 2014-04 | 2014-05 | 1 | 20% |

- **About two-thirds of Volve's oil was produced after water breakthrough.**
- **F-12's January 2015 workover cut its water cut from 96% to 44%** (a water shut-off). The water cut then climbed again, faster than the first time.
- **From 2011, 60–75% of the injected water volume was produced back** each year: the flood was cycling water.
- After breakthrough, **log(WOR) rises roughly linearly with time**, the classic water-oil-ratio diagnostic. Note that log(WOR) = logit(water cut).
- **Wellhead temperature rises (+0.44) and wellhead pressure falls (−0.69) as water cut increases**: cheap surface indicators of watering-out.

![Breakthrough timing](../images/figures/water_breakthrough_timing.png)

![Water cut and WOR diagnostics](../images/figures/water_cut_and_wor_diagnostics.png)

## Outliers and interventions
- A rolling-median filter (more than 3 robust standard deviations **and** more than 10 pp from the 5-month median) flags **2 months**:
  F-12's May 2008 blip and the January 2015 workover transition month.
- A **segment rule** (water cut more than 20 pp below its previous 6-month maximum) detects the F-12 workover, so the trend models refit after it.

## Feature engineering
Months on production, **logit water cut (= log WOR)** so that forecasts stay between 0 and 1, lagged logit water cut (1–3 months),
3-month change in water cut, and the intervention/segment flag.

## Models (last 12 months of each well held out)
| Model | Description |
|---|---|
| Naive (baseline) | Mean water cut of the last 3 training months, held flat |
| Linear trend | Straight line through the last 12 months of the latest segment, clipped to [0, 1] |
| log(WOR) trend | Straight line in logit(water cut) vs time over the latest post-breakthrough segment (≤ 24 months): an S-curve in water cut |
| Autoregressive ML | Global linear regression of logit water cut on its previous 3 months, forecast recursively |

## Evaluation metrics
- **Primary: MAE of water cut in percentage points (pp).** Water cut is bounded and comparable across wells of any size, so MAE reads
  directly as "typically off by X points". The average error is what matters for planning water-handling capacity.
- **Secondary: error at month 12** (forecast − actual, pp). It shows systematic over- or under-prediction of where the well will be in a year.

## Results

| Model | Mean water-cut MAE (pp) | Mean abs. error at month 12 (pp) | MAE without F-15 D (pp) |
|---|---|---|---|
| Naive (last 3 months flat) | 19.0 | 24.0 | 13.2 |
| Linear trend | 16.2 | 18.0 | 11.1 |
| log(WOR) trend | 13.6 | 16.4 | 7.4 |
| **Autoregressive ML** | **9.0** | **9.2** | **4.5** |

![Water-cut error heatmaps](../images/figures/water_cut_error_heatmaps.png)

![Water-cut forecasts vs actual](../images/figures/water_cut_forecast_vs_actual.png)

## Interpretation
- **The ML model halves the naive error.** Water cut keeps rising after breakthrough, so holding it flat under-predicts every well.
- **Why ML wins here, when it lost in part 2:** log(WOR) rises at a broadly similar pace across wells (about 1.6 per year, i.e. WOR multiplying
  roughly fivefold a year). One shared model captures that pace, while its lag inputs anchor each forecast to the well's latest level.
- **The per-well log(WOR) trend is excellent on long, smooth histories** (F-14: 0.3 pp, F-12 after the workover: 5.0 pp), but it overshoots on
  short, noisy ones (F-1 C: +24 pp at month 12).
- **The segment rule matters:** without it, the linear trend fitted through F-12's workover drop and predicted *falling* water cut.
- **F-15 D cannot be forecast from history:** water cut jumped from 7% to 34% in August 2015, the same month as the restart that doubled
  its oil rate in part 2. Every model misses it by 27–42 pp.

## Outlook: reaching 95% water cut
| Well | Last data month | Last water cut | Estimated month at 95% |
|---|---|---|---|
| F-14 | 2016-07 | 96.6% | already reached |
| F-12 | 2016-08 | 88.4% | 2017-02 |
| F-15 D | 2016-07 | 58.6% | 2017-04 (least certain) |
| F-1 C | 2016-04 | 72.7% | 2017-04 (least certain) |
| F-11 | 2016-09 | 84.5% | 2017-05 |

Every remaining well would have reached the economic limit within about a year. That is consistent with Volve's actual **shutdown in September 2016**.

![Water-cut outlook](../images/figures/water_cut_outlook.png)

## Next steps
1. Classification: will a well cross 90% or 95% water cut within 6–12 months (evaluated with recall and precision)?
2. Add drivers: injection by injector (part 4), WHT, choke, and the part 1 virtual-gauge BHP.
3. Combine with the part 2 oil forecast to forecast total liquid and the water-handling load.
4. Uncertainty bands on the 95% crossing dates.
