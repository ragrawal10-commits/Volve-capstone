# Part 4: Field-Level Pressure Support from Water Injection

**Notebook:** [notebooks/04_injection_pressure_support.ipynb](../notebooks/04_injection_pressure_support.ipynb) · [Back to project README](../README.md)

## Goal
Volve's reservoir pressure was maintained by water injection from F-4 and F-5. This part asks, **at field level**:
1. How did injection compare with voidage (the reservoir volume removed by production)?
2. What happened to reservoir pressure?
3. Does a **material-balance model**, pressure vs cumulative net injection, explain and predict the pressure better than simpler baselines?

### Why field level rather than injector-by-injector connectivity?
An initial exploration tried to estimate which injector supports which producer (for example with a capacitance-resistance model).
It is **not identifiable from this data**:
- producer rates are set by chokes, workovers and facility limits, so a rate-based capacitance-resistance model did worse than a naive baseline;
- **F-4 and F-5 were operated as a pair**: F-4 took 46–60% of total injection in 90% of months, and on only about 150 days did one run without the other.

The field-level question is well posed, and it matters for reservoir management.

## Key concepts
- **Voidage** (reservoir m³) = $B_o \times$ oil produced + $B_w \times$ water produced.
- **Voidage replacement ratio (VRR)** = injected reservoir volume ÷ voidage. VRR > 1 means pressure should rise.
- **Material balance** (undersaturated reservoir): $p \approx p_0 + \dfrac{\text{cumulative injection} - \text{cumulative voidage}}{c_t V_p}$.

## Data and cleaning
- Daily Production Data: all production (including F-5's producing months in 2016) and all injection, summed per day.
- No duplicates. **4 negative volumes** clipped to 0. Missing injection volumes are treated as zero flow.
- **Injectors have no pressure measurements** (BHP and WHP 100% missing), so reservoir pressure was reconstructed from **producer shut-ins**:
  50 episodes of at least 3 consecutive shut-in days, one reading per episode (the last, most built-up day).
- **Outliers:** 3 episodes where pressure *fell* by more than 20 bar during a shut-in (physically implausible) were removed, leaving **47 pressure points**.
- **Assumed PVT:** $B_o = 1.3$, $B_w = 1.02$ (no PVT data in the dataset), with a sensitivity test over $B_o$ = 1.2–1.4.

## Exploratory findings
- **VRR ≥ 1 every year:** 1.2 in 2009, about 1.03–1.06 from 2011, and about 1.08 over field life (base case).
- From 2010, **most of the voidage is produced water**, so the field was cycling injected water (see part 3).
- **GOR flat at ~150 Sm³/Sm³** (range 140–163) in every well and year. The reservoir **stayed above its bubble point**, so free gas is not part of the voidage.
- **Reservoir pressure rose from ~270 to ~300 bar in 2008–2010** (strong over-injection) and was **maintained at about 285–305 bar** until 2016.
- The highest readings, **335–346 bar**, came at the end of field life (F-14 and F-15 D after shut-ins of more than 2 months), while F-4 injected at its highest
  rates (~9,000 Sm³/day in May–June 2016) and production wound down. Production ended on 17 September 2016.

![Injection vs voidage and VRR](../images/figures/pressure_injection_vs_voidage.png)

![Pressure history vs net injection](../images/figures/pressure_history_vs_net_injection.png)

## Feature engineering
- **Cumulative net injection** (million rm³) up to each shut-in: the material-balance driver.
- **log(shut-in days):** corrects for incomplete build-up (a 20-day shut-in reads ~18 bar higher than a 4-day one).
- **Years since 2008:** the time-trend baseline.
- **Well offset:** accounts for different gauge depths.

## Models and evaluation
OLS regressions on the 47 pressures, all with per-well offsets:

| Model | Formula |
|---|---|
| Constant pressure (baseline) | `P ~ WELL` |
| Constant + build-up | `P ~ WELL + log(days)` |
| Time trend | `P ~ WELL + log(days) + years` |
| **Material balance** | `P ~ WELL + log(days) + cumulative net injection` |

- **Metric: RMSE in bar** on held-out pressures (pressure units; penalises large misses), with MAE alongside.
- **Validation:** a time split (train before July 2015, test on the 18 later points) and **leave-one-year-out cross-validation**, because the data is small.

## Results

| Model | Leave-one-year-out RMSE (bar) | Time-split RMSE (bar) | In-sample R² |
|---|---|---|---|
| Constant pressure (baseline) | 18.9 | 20.9 | 0.07 |
| Constant + build-up | 19.7 | 18.7 | 0.29 |
| Time trend | 19.1 | 19.0 | 0.48 |
| **Material balance** | **14.8** | **15.5** | **0.62** |

- Material balance cuts the held-out error by **~21% (leave-one-year-out)** and **~26% (time split)** against the baseline. A plain time trend does
  no better than the baseline, so pressure follows the **injection–voidage balance**, not the calendar.
- **Pressure response: ~25 bar per million rm³ of net injection** (95% CI 16–33, p < 0.001). That implies $c_t V_p$ ≈ **40,000 rm³ per bar**:
  injecting 40,000 rm³ more than is produced raises pressure by about 1 bar.
- **Sensitivity to $B_o$:** 18–41 bar per million rm³ for $B_o$ = 1.2–1.4. The term is always significant and always beats the baseline.

![Model comparison](../images/figures/pressure_model_comparison.png)

## Conclusions
- **Injection was sufficient:** VRR ≥ 1 throughout, no free gas, and pressure held at or above its 2008 level for the whole field life.
- A simple **material-balance model explains the pressure history** and predicts unseen years better than constant or trend baselines.

## Limitations
- Only 47 pressure points, mostly after 2014; wide confidence intervals.
- Assumed PVT. Any aquifer support would be attributed to injection.
- Shut-in pressures only approximate reservoir pressure (incomplete build-up, different gauge depths).
- Field level only: injector-by-injector connectivity is not identifiable from this data.

## Next steps
1. Add aquifer influx (for example a Fetkovich aquifer) to the material balance.
2. Use the part 1 virtual-gauge BHP to fill the pressure history between shut-ins.
3. Horner analysis of the longest shut-ins to extrapolate true reservoir pressure.
4. Revisit connectivity using the ~150 days when only one injector ran.
