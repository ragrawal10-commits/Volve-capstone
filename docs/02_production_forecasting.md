# Part 2: Production Forecasting (Decline-Curve Analysis vs Machine Learning)

**Notebook:** [notebooks/02_production_forecasting.ipynb](../notebooks/02_production_forecasting.ipynb) · [Back to project README](../README.md)

## Goal
Forecast each Volve producer's **monthly oil rate and 12-month cumulative oil** from its production history, and compare the
industry-standard Arps decline curves with a naive baseline and a machine-learning model. These forecasts drive production budgets,
reserves reporting and decisions on well interventions.

## Data
- **Daily Production Data** sheet aggregated to well-months (the modelling source).
- **Monthly Production Data** sheet (official monthly figures), used to validate the daily data.
- Producers F-12, F-14, F-11, F-15 D and F-1 C. F-5 is excluded (only 5 producing months). In total 305 well-months, 290 after cleaning.

## Data cleaning
| Issue | Action |
|---|---|
| Monthly sheet: first row holds units (`Sm3`, `hrs`), so every volume column loads as text | Dropped the units row; converted columns to numbers |
| Injection records | Removed (no oil production) |
| 4 negative daily volumes | Clipped to 0 (allocation errors) |
| Months with < 3 producing days or zero oil | Removed (15 well-months): rates from a few hours of flow are unrepresentative |
| Duplicates | None found (daily rows or (well, month) keys) |

**Validation:** summed daily volumes match the official monthly figures within ±1% in **100% of the 293 well-months** compared.

## Exploratory findings
- Field total **10.0 million Sm³ of oil**. **F-12 (46%) and F-14 (39%)** delivered about 85% of it.
- F-12 and F-14 show classic decline from a 2008–2009 plateau. **F-12 jumps back up in January 2015**, the signature of a well intervention.
- **Water cut rises in every well** (F-14 ≈ 97% and F-12 ≈ 88% by 2016), and this drives the oil decline. GOR is stable at ~150 Sm³/Sm³.
- Median uptime stays high (86–99%) every year, but individual months vary a lot. The model therefore forecasts the **on-stream rate**
  (volume ÷ producing days), which separates reservoir decline from downtime.

![Monthly oil rate per well](../images/figures/forecast_semilog_rate_history.png)

## Outliers
A rolling-median filter flags months whose log-rate is more than 3 robust standard deviations **and** more than ~35% away from the
5-month local median. It flags **3 restart spikes or dips**, which are excluded from curve fitting but kept in the test set.

## Feature engineering
Months on production, cumulative oil, log oil rate, lagged log rates (1–3 months) and water cut. A **decline-segment rule**
(rate > 1.5× the previous 6-month maximum) detects interventions, so the decline curves are fitted only to the latest decline period.

## Models
Test set: the **last 12 producing months of each well**. Training data: everything before.

| Model | Description |
|---|---|
| Naive (baseline) | Average rate of the last 3 training months, held flat |
| Arps exponential | $q = q_i e^{-D_i t}$, fitted to log-rate over the latest decline segment (≤ 36 months) |
| Arps hyperbolic | $q = q_i / (1 + b D_i t)^{1/b}$, with $0 < b \le 1$ |
| Autoregressive ML | One linear regression on all wells: log-rate from the last 3 months' log-rates, forecast recursively |

## Evaluation metrics
- **Primary: RMSE of the monthly on-stream oil rate (Sm³/day).** It is in physical units and penalises large misses (facility and intervention planning).
- **Secondary: 12-month cumulative oil error (%).** The business metric (budgets and reserves are in volume). It is scale-free across
  wells, and its sign shows over- or under-forecasting. It uses actual producing days, so downtime does not distort it.

## Results

| Model | Mean rate RMSE (Sm³/day) | Mean abs. cumulative error |
|---|---|---|
| Naive (last 3 months flat) | 242 | 61.7% |
| **Arps exponential** | **121** | **29.9%** |
| Arps hyperbolic | 126 | 30.4% |
| Autoregressive ML | 150 | 37.2% |

| Well | Best model | RMSE (Sm³/day) | Cumulative error | Comment |
|---|---|---|---|---|
| F-14 | Arps exponential | 17 | +9% | Long, clean decline: the textbook DCA case |
| F-12 | Arps exponential | 103 | +36% | Fitted after the 2015 workover; the boost faded faster than 8 months suggested |
| F-11 | Arps (either) | ~257 | −29% | Only 6 months of steep decline to fit; the well then levelled off |
| F-15 D | Autoregressive / naive | 84–87 | −35 to −38% | Rate doubled after a shut-in at the start of the test period: not predictable from history |
| F-1 C | Autoregressive ML | 98 | +17% | Short, noisy history; all models within about ±20% on volume |

![Forecast error heatmaps](../images/figures/forecast_error_heatmaps.png)

![Forecasts vs actual](../images/figures/forecast_vs_actual_by_well.png)

## Interpretation
- **Decline-curve analysis halves the naive baseline's error** on both metrics. Ignoring decline over-forecasts every declining well.
- **Exponential ≈ hyperbolic.** The fitted $b$ ends at a bound (0.01 or 1.0) in every well: short, noisy segments cannot pin it down.
  The simpler, more conservative exponential model is just as accurate.
- **The ML model is weaker than DCA.** Its lag coefficients sum to ~1, so it applies one shared decline (~2.6% per month at 1,000 Sm³/day)
  to every well. That is too slow for the steep decliners, because the model has no well-specific information.
- **The biggest errors come from operational events** (workovers, restarts after shut-ins). These are not in the rate history, so no
  history-only model can foresee them.
- RMSE is dominated by high-rate wells, which is why the scale-free cumulative error is reported alongside it. Both metrics rank the models the same way.

## Next steps
1. Rolling-origin back-testing (several cut-off dates) for a more robust comparison.
2. Probabilistic P10/P50/P90 forecasts by bootstrapping the decline fits.
3. ML with physical drivers (water cut, choke, WHP, the part 1 virtual-gauge BHP) and well-specific terms.
4. Estimated ultimate recovery (EUR) to an economic limit rate.
5. Water-cut trends lead into **part 3: water-breakthrough prediction**.
