# Part 5: Downtime and Anomaly Detection

**Notebook:** [notebooks/05_downtime_anomaly_detection.ipynb](../notebooks/05_downtime_anomaly_detection.ipynb) · [Back to project README](../README.md)

## Goal
Shut-ins, restarts and odd sensor readings complicated every earlier part. This part makes them the subject:
1. How much **downtime** did each well have, of what kind, and how much **oil was deferred**?
2. Can shut-ins be **predicted days in advance** from surface data?
3. Can each day's operating state (full, partial, shut-in) be **detected from wellhead sensors alone**, to audit the logged on-stream hours?
4. Can an **unsupervised** model flag abnormal operating days that correspond to real events?

## Data and cleaning
- Daily Production Data, the five producers (F-12, F-14, F-11, F-15 D, F-1 C). No duplicates. **4 negative volumes** clipped to 0.
- **Operating state** from on-stream hours: shut-in (< 1 h), partial (1–23 h), full (≥ 23 h). That gives 7,102 full, 775 partial and 1,124 shut-in well-days.
- **Shut-in episodes** = runs of consecutive shut-in days per well (128 episodes). An episode is **field-wide** if at least 80% of producers were down on its first day.
- Detection uses only the near-complete wellhead sensors (WHP, WHT, choke, choke ΔP; < 3% missing). Annulus pressure (14% missing) and BHP are not used.
  Rows with missing sensors are dropped (8,656 of 9,001 kept).
- **Leakage guard:** oil, gas and water volumes are excluded from detection because they are allocated from the logged hours.

## Exploratory findings
- Episodes are mostly short (median **2 days**), but episodes longer than a week hold **over 80% of shut-in days**.
- **48 of 128 episodes were field-wide** (facility trips, and the August–September 2012 turnaround). The other 80 were single-well events.
- **Deferred oil ≈ 1.05 million Sm³, about 10% of production** (upper bound). It assumes each well would have kept its recent 30-day median full-day rate.
  Single-well events account for ~70%, field-wide ~30%. Losses peaked in 2009 and 2011.
- F-1 C and F-15 D lost the largest share relative to output (63% and 27%). They were short-lived wells with frequent stops.

![Monthly downtime heatmap](../images/figures/downtime_heatmap.png)

![Deferred oil per year](../images/figures/downtime_deferred_oil.png)

## Question 2: predicting shut-ins in advance
Logistic regression and random forest, predicting a shut-in within the next 3 days from the current day's sensors, rates, 7-day changes and
shut-in history. Trained on 2008–2013, tested on 2014–2016. Metrics: **ROC-AUC and PR-AUC**, because positives are rare (2.5%).

| Model | ROC-AUC | PR-AUC |
|---|---|---|
| Random guess | 0.50 | 0.03 |
| Logistic regression | 0.44 | 0.02 |
| Random forest | 0.42 | 0.03 |

**Not predictable.** Shut-ins are planned work or facility trips that leave no trace in the wellhead data beforehand. That is a useful negative result.

## Question 3: detecting the operating state from sensors
- **Features:** WHP, WHT, choke opening and choke ΔP, plus their change from the previous day (*real-time*). The *audit* version also adds the change to the next day.
- **Validation:** leave-one-well-out (each well predicted by a model trained on the other four).
- **Primary metric: macro F1.** It weights the three states equally. Full days are 80% of the data, so accuracy would reward always predicting "full".
  Per-class recall is also reported, because missed downtime is the costly error.

| Model | Macro F1 | Recall: full | Recall: partial | Recall: shut-in |
|---|---|---|---|---|
| Rule: choke < 1% (baseline) | 0.54 | 1.00 | 0.00 | 0.55 |
| Logistic regression (real-time) | 0.62 | 0.69 | 0.60 | 0.97 |
| Random forest (real-time) | 0.83 | 0.92 | 0.77 | 0.97 |
| **Random forest (audit)** | **0.84** | **0.93** | **0.80** | **0.97** |

- The random forest finds 97% of shut-in days and 80% of partial days on unseen wells. **Wellhead temperature and choke opening** are the top features.
- The choke rule misses almost half the shut-ins (the choke is often left open on a stopped well).
- About **8% of well-days disagree with the logged hours**. Around 240 days logged as full look shut-in to the sensors (closed choke, cold wellhead, low oil),
  making them candidates for an hours audit.

![Detection results](../images/figures/downtime_detection_results.png)

## Question 4: unsupervised anomaly detection
An **Isolation Forest** runs on full producing days. Inputs are each variable's robust deviation from the well's 15-day rolling median (MAD-scaled,
capped at ±20), and the model flags the 2% most isolated days (142 days).

- **Validation without labels:** 65% of flagged days lie within ±3 days of downtime, against 29% of normal days, a **2.3× lift**.
- The top anomalies include a wellhead-pressure sensor reading **0 bar on a 2,200 Sm³ oil day** (F-14, 5 Sep 2009), F-11 choked back to 4–12% for
  four days in March 2015 (WHP jumping to ~100 bar), and pressure jumps at restarts.
- Most flags are on F-12 and F-14 in 2008–2010, the high-rate years with the most operational change.

![F-14 anomalies](../images/figures/downtime_anomalies_f14.png)

## Conclusions
- Downtime cost roughly **10% of the field's oil**, mostly through single-well events.
- **Shut-ins cannot be forecast** from this data, but they **can be detected reliably** from wellhead sensors (macro F1 0.84 vs 0.54 for a choke rule).
- Unsupervised anomalies cluster around real operational events and expose sensor faults and unusual choke operations.

## Limitations
- Labels come from logged on-stream hours, which are imperfect. Some apparent model errors are probably logging errors.
- Deferred oil assumes the recent rate continued, so it is an upper bound after long or permanent shut-ins.
- No anomaly ground truth. The 2% contamination rate is a choice.
- Daily averages hide intra-day events.

## Next steps
1. Audit and correct on-stream hours with the detector, then recompute the uptime-based rates used in part 2.
2. Use anomaly flags as a cleaning step for parts 1–4.
3. With hourly data or maintenance logs, revisit predicting unplanned trips.
4. Combine the part 1 virtual gauge with the anomaly detector to separate sensor faults from real well events.
