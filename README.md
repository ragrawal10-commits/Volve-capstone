# Volve Field Production Analytics: Capstone Project

Capstone project using Equinor's open **Volve** North Sea field data, organised in five parts.

**GitHub repository:** [github.com/ragrawal10-commits/Volve-capstone-EDA](https://github.com/ragrawal10-commits/Volve-capstone-EDA)

| Part | Topic | Notebook | Report | Status |
|---|---|---|---|---|
| 1 | Virtual downhole gauge: predicting flowing bottom-hole pressure (FBHP) | [01_fbhp_eda_baseline.ipynb](notebooks/01_fbhp_eda_baseline.ipynb) | this README (below) | EDA + baseline done |
| 2 | Production forecasting: decline curves vs ML | [02_production_forecasting.ipynb](notebooks/02_production_forecasting.ipynb) | [docs/02_production_forecasting.md](docs/02_production_forecasting.md) | EDA + models done |
| 3 | Water breakthrough and water-cut forecasting | [03_water_breakthrough.ipynb](notebooks/03_water_breakthrough.ipynb) | [docs/03_water_breakthrough.md](docs/03_water_breakthrough.md) | EDA + models done |
| 4 | Field-level pressure support from water injection | [04_injection_pressure_support.ipynb](notebooks/04_injection_pressure_support.ipynb) | [docs/04_injection_pressure_support.md](docs/04_injection_pressure_support.md) | EDA + models done |
| 5 | Downtime and anomaly detection | [05_downtime_anomaly_detection.ipynb](notebooks/05_downtime_anomaly_detection.ipynb) | [docs/05_downtime_anomaly_detection.md](docs/05_downtime_anomaly_detection.md) | EDA + models done |

## Data
- Source: [Equinor Volve data sharing](https://www.equinor.com/energy/volve-data-sharing). Daily production sheet: 15,634 rows × 24 columns,
  7 wellbores (5 producers, 2 water injectors), Sep 2007 – Dec 2016.
- Licence: CC BY-NC-SA 4.0 (see [license.txt](license.txt)). Data owners: Equinor (operator), ExxonMobil, Bayerngas and the
  Norwegian Petroleum Directorate. Non-commercial use only; the data shall not be resold.

## Repository structure
```
├── README.md                          project summary (this file)
├── requirements.txt                   Python dependencies
├── license.txt                        Volve data licence
├── data/
│   └── Volve_production_data.xlsx     raw daily and monthly production data
├── docs/
│   ├── 02_production_forecasting.md   part 2 report: findings and results
│   ├── 03_water_breakthrough.md       part 3 report: findings and results
│   ├── 04_injection_pressure_support.md  part 4 report: findings and results
│   └── 05_downtime_anomaly_detection.md  part 5 report: findings and results
├── images/
│   ├── volve_offshore_platform.jpg    platform photo shown in the notebooks
│   └── figures/                       key plots exported by the notebooks
└── notebooks/
    ├── 01_fbhp_eda_baseline.ipynb     part 1: EDA, cleaning, feature engineering, baseline model
    ├── 02_production_forecasting.ipynb  part 2: decline-curve analysis vs ML forecasting
    ├── 03_water_breakthrough.ipynb    part 3: water breakthrough and water-cut forecasting
    ├── 04_injection_pressure_support.ipynb  part 4: field-level pressure support (material balance)
    └── 05_downtime_anomaly_detection.ipynb  part 5: downtime cost, state detection, anomaly detection
```

## How to run
```bash
git clone https://github.com/ragrawal10-commits/Volve-capstone.git
cd Volve-capstone
pip install -r requirements.txt
jupyter notebook notebooks/   # open a notebook and run all cells; paths are relative to notebooks/
```

# Part 1: Virtual Downhole Gauge

Exploratory data analysis, data cleaning, feature engineering and a baseline regression model that estimates daily
**flowing bottom-hole pressure (FBHP)** from surface measurements.

**Notebook:** [notebooks/01_fbhp_eda_baseline.ipynb](notebooks/01_fbhp_eda_baseline.ipynb)

## Problem
FBHP is measured by permanent downhole gauges that cost USD 50,000–100,000 and often fail within 1–2 years; replacing one needs rig time.
A *virtual gauge*, a model that predicts FBHP from cheap and reliable surface data (wellhead pressure and temperature, choke, production rates),
lets engineers keep monitoring wells after the gauge dies. In Volve, well **F-12 produced for ~1,900 days without a working gauge**.

## Summary of findings

### Data quality and cleaning
- **No duplicate rows** and no duplicate (date, well) keys.
- **Missing values are structural:** injection wells have no pressure or rate data, and producers have no injection volume.
  These rows were **filtered out rather than imputed**.
- **Zeros often mean "missing":** shut-in days and dead gauges report 0. Removing shut-in days and days without a valid gauge
  leaves **5,952 of 9,161** production records.
- Small input gaps (2 wellhead-pressure values, 929 annulus-pressure values) were imputed per well (forward-fill, then the well median).
  3 negative water volumes were clipped to 0.

![Missing values by well](images/figures/missing_values_by_well.png)

### Outliers
- **25-hour days are real:** they fall only on the last Sunday of October, when daylight saving time ends. They were kept, and rates are normalised by actual hours.
- Start-up and choke-change spikes are real operating conditions and were kept.
- **9 BHP readings below 150 bar** (down to ~2 bar) are gauge malfunctions and were removed. **5,943 rows** are used for modelling.

![Outlier boxplots](images/figures/outlier_boxplots.png)

### EDA insights
- BHP declines over each well's life as the reservoir depletes. F-15 D runs at a lower pressure (~200 bar) than the other wells (~230–260 bar).
- **Water cut climbs from ~0% in 2008 to a median of over 80% in 2016**, and it is the strongest single driver of BHP (a heavier fluid column means higher BHP).
- **Target-leakage trap:** `AVG_DP_TUBING` equals BHP − WHP exactly (99.9% of rows within 0.01 bar), so it is computed *from* the gauge.
  It was excluded from the model, along with downhole temperature.

![BHP history](images/figures/bhp_history_by_well.png)

### Feature engineering
Flow rates normalised to 24 hours, liquid rate, water cut, gas-oil ratio, days on production, 7-day rolling wellhead pressure, and a choke-change flag.

### Baseline model
Target: daily BHP (bar). Train on four producers and **test on the unseen well F-15 D**. A well-level split mirrors real use and avoids leakage between neighbouring days.

| Model (test well F-15 D) | RMSE (bar) | MAE (bar) | Bias (bar) | R² |
|---|---|---|---|---|
| Dummy (training mean) | 41.0 | 39.8 | +39.4 | −12.0 |
| **Linear regression (baseline)** | **14.6** | **12.9** | −5.1 | −0.66 |
| Random forest | 20.1 | 18.2 | +16.2 | −2.1 |

Leave-one-well-out CV (mean RMSE over the 5 producers): **linear 15.1 bar**, random forest 19.1 bar, dummy 25.8 bar.

**Metric choice:** **RMSE in bar** is the primary metric. It is in the target's units, so engineers can read it directly, and it penalises
large misses, which matter most for safety and drawdown decisions. R² is negative on F-15 D because that well's pressure barely varies
(std ≈ 11 bar), so R² is a poor guide for a single steady well.

**Interpretation:** surface data alone cuts the error by **~64%** compared with the naive predictor. An RMSE of ~15 bar (~6–7% of typical FBHP)
is good enough to follow trends but not yet to replace a gauge. The random forest cannot extrapolate below the pressure range it was trained on,
so the linear model wins for an unseen low-pressure well.

![Predicted vs actual](images/figures/baseline_predicted_vs_actual.png)

### Part 1 next steps
Physics-based features (hydrostatic head from water cut, well depth), stronger models, and reconstructing F-12's missing BHP history.

# Part 2: Production Forecasting

Forecasts each producer's monthly oil rate and 12-month cumulative oil, comparing Arps decline curves with a naive baseline and an
autoregressive ML model (last 12 months of each well held out).
**Full report: [docs/02_production_forecasting.md](docs/02_production_forecasting.md)** · **Notebook: [notebooks/02_production_forecasting.ipynb](notebooks/02_production_forecasting.ipynb)**

| Model | Mean rate RMSE (Sm³/day) | Mean abs. 12-month cumulative error |
|---|---|---|
| Naive (last 3 months flat) | 242 | 61.7% |
| **Arps exponential** | **121** | **29.9%** |
| Arps hyperbolic | 126 | 30.4% |
| Autoregressive ML | 150 | 37.2% |

Key findings: the daily data matches the official monthly figures (100% of well-months within ±1%). Decline-curve analysis halves the naive
error and forecasts steady decliners well (F-14: +9% on volume). The largest errors come from interventions and restarts (F-12's 2015
workover, F-15 D's 2015 restart), which no history-only model can foresee.

# Part 3: Water Breakthrough and Water-Cut Forecasting

Finds when water broke through in each producer, forecasts water cut 12 months ahead (last 12 months of each well held out), and estimates
when each well reaches a 95% water-cut economic limit.
**Full report: [docs/03_water_breakthrough.md](docs/03_water_breakthrough.md)** · **Notebook: [notebooks/03_water_breakthrough.ipynb](notebooks/03_water_breakthrough.ipynb)**

| Model | Mean water-cut MAE (percentage points) | Mean abs. error at month 12 (pp) |
|---|---|---|
| Naive (last 3 months flat) | 19.0 | 24.0 |
| Linear trend (latest segment) | 16.2 | 18.0 |
| log(WOR) trend (latest segment) | 13.6 | 16.4 |
| **Autoregressive ML** | **9.0** | **9.2** |

Key findings: about two-thirds of Volve's oil was produced after water breakthrough. F-12's January 2015 workover cut its water cut
from 96% to 44%. From 2011, 60–75% of the injected water came back each year. The ML model halves the naive error. The trend outlook puts
every remaining well at 95% water cut by mid-2017, consistent with the field's September 2016 shutdown.

# Part 4: Field-Level Pressure Support from Water Injection

Asks whether water injection kept the reservoir pressure up, using voidage replacement and a material-balance model of reservoir
pressure (reconstructed from 47 producer shut-ins). Injector-by-injector connectivity turned out not to be identifiable: F-4 and F-5 were run as
a ~50/50 pair, and producer rates are set by chokes and facilities. The analysis is therefore at field level.
**Full report: [docs/04_injection_pressure_support.md](docs/04_injection_pressure_support.md)** · **Notebook: [notebooks/04_injection_pressure_support.ipynb](notebooks/04_injection_pressure_support.ipynb)**

| Model (all with per-well offsets) | Leave-one-year-out RMSE (bar) | Time-split RMSE (bar) |
|---|---|---|
| Constant pressure (baseline) | 18.9 | 20.9 |
| Constant + shut-in build-up | 19.7 | 18.7 |
| Time trend | 19.1 | 19.0 |
| **Material balance (cumulative net injection)** | **14.8** | **15.5** |

Key findings: the voidage replacement ratio was ≥ 1 every year (~1.08 over field life, with assumed PVT), and the GOR stayed flat at ~150, so the
reservoir stayed above its bubble point. Pressure rose from ~270 to ~300 bar in 2008–2010 and was then maintained. Each million rm³ of net injection
raised pressure by ~25 bar (c<sub>t</sub>V<sub>p</sub> ≈ 40,000 rm³/bar).

# Part 5: Downtime and Anomaly Detection

Quantifies downtime and deferred oil, tests whether shut-ins can be predicted in advance, detects each day's operating state
(full / partial / shut-in) from wellhead sensors alone, and flags abnormal producing days with an Isolation Forest.
**Full report: [docs/05_downtime_anomaly_detection.md](docs/05_downtime_anomaly_detection.md)** · **Notebook: [notebooks/05_downtime_anomaly_detection.ipynb](notebooks/05_downtime_anomaly_detection.ipynb)**

| State detection (leave-one-well-out) | Macro F1 | Shut-in recall | Partial recall |
|---|---|---|---|
| Rule: choke < 1% (baseline) | 0.54 | 0.55 | 0.00 |
| Logistic regression | 0.62 | 0.97 | 0.60 |
| **Random forest (wellhead sensors only)** | **0.84** | **0.97** | **0.80** |

Key findings: downtime deferred about 1.05 million Sm³ of oil (~10% of production, an upper bound), 70% of it from single-well events.
Shut-ins **cannot be predicted** days ahead from surface data (ROC-AUC ≈ 0.5: they are planned or facility-driven), but they **can be detected**
from wellhead temperature and choke readings. Isolation Forest anomalies are 2.3× more likely than normal days to sit next to downtime, and they
expose sensor faults (for example 0 bar wellhead pressure on a 2,200 Sm³ oil day).

# Next steps across the project
- Use the part 5 state detector to audit on-stream hours, and its anomaly flags to clean the inputs of parts 1–4.
- Use the part 1 virtual gauge to densify the part 4 pressure history between shut-ins.
