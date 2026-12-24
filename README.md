# NYC Yellow Taxi High-Volume Analytics & Tipping Behavior Pipeline

An end-to-end, **$0-cost local analytics pipeline** built with **DuckDB**, **Python**, **SciPy**, and **Statsmodels** to audit, clean, and statistically model **7.12 million** 2026 NYC Yellow Taxi trips (Jan–Feb 2026).

---

## Executive Insights

* **Traffic Duration Hurts Tips—Distance Does Not:** Once trip duration is controlled for in our OLS regression ($R^2 = 0.223$), `trip_distance` is statistically insignificant ($p = 0.413$). Meanwhile, every extra minute spent in traffic reduces tip percentage by **0.28 percentage points** ($p < 0.001$)—meaning a 10-minute traffic delay costs a driver nearly **2.8 pp** in tips.
* **Significant Borough Tipping Gap:** Relative to Manhattan pickups, **Bronx** ($-14.51$ pp) and **Brooklyn** ($-13.85$ pp) pickups tip substantially lower, while **Queens** ($+0.92$ pp) tips slightly higher—driven largely by JFK and LaGuardia airport traffic.
* **Rush Hour Commuters Tip More:** Welch's t-test confirms weekday rush hour trips average **24.65%** vs. **23.80%** off-peak ($+0.85$ pp, $t = 11.44$, $p = 2.72 \times 10^{-30}$). Controlling for borough and duration, rush hour adds **$+1.07$ pp**, while weekend trips dip by **$-0.63$ pp**.
* **Domain Catch (Cash vs. Credit Card):** NYC taximeters only record tips on Credit Card transactions (cash tips are logged as `$0`). All tipping models were strictly filtered to Credit Card trips to prevent zero-inflation bias.

---

## Visual Summary

### Mean Credit Card Tip % by Pickup Borough (95% CI)
<img width="1350" height="750" alt="tip_by_borough" src="https://github.com/user-attachments/assets/2eb0405a-02b7-45dd-ac20-f74ccc1c1f7e" />

### OLS Regression: Statistically Significant Drivers of Tip %
<img width="1299" height="697" alt="ols_tip_drivers (1)" src="https://github.com/user-attachments/assets/a67a7cf8-fa33-48c2-9495-16a665a1d3a3" />

---

## Pipeline Architecture

```text
NYC TLC Parquet Files (7.12M rows) + Taxi Zone Lookup CSV
   │
   ▼  Stage 1: Data Quality Audit (DuckDB SQL)
      Flags out-of-range dates, negative fares, impossible durations, & missing passengers
   │
   ▼  Stage 2: Cleaning & Feature Engineering (DuckDB -> ZSTD Parquet)
      Retains 6.70M clean rows (94.09%); engineers speed_mph, tip_pct, is_rush_hour
   │
   ▼  Stage 3: Statistical Modeling (Python, SciPy, Statsmodels)
      Welch's t-test + OLS Regression on a 200k Credit Card reservoir sample<img width="1350" height="750" alt="ols_tip_drivers" src="https://github.com/user-attachments/assets/1ff1c712-f81e-48ee-94d2-672ab88753a8" />
