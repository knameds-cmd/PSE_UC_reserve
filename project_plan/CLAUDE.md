# CLAUDE.md — Reserve Sizing Working Notes

## Project Context

EL5011 Project 2 (Power System Economics, Prof. Jip Kim, KENTECH).
Building a **data-driven reserve sizing methodology** for the Korean electricity market and validating it against the current KEMOR baseline.

**Scope of this directory**: Reserve sizing pipeline only (Steps 1–5 of methodology). UC implementation lives separately and consumes the CSV reserve schedules this pipeline produces.

**Authoritative reference**: `Reserve_Sizing_Methodology.md`. When in doubt, defer to it; this file is the executive summary.

## Locked Decisions (do not change without confirming)

1. **3-tier time-based reserve**: Fast (≤10 min), Slow (10–60 min), Standby (KEMOR fixed, not modeled here). Only Fast and Slow are sized from data.
2. **Uncertainty sources**: demand forecast error (direct from KPX 5-min), PV/wind STL remainder (mainland only, ESS-clipped at sunrise/sunset).
3. **Coupling**: Student-t copula on $(e_D, e_{PV}, e_W)$, fitted per 6-hour time block (4 blocks: 00-06, 06-12, 12-18, 18-24).
4. **Sizing**: quantile of NetLoadUnc distribution at confidence level α (up/down separated).
5. **Validation**: walk-forward out-of-sample backtest on held-out real data. **Never** validate by sampling from the fitted distribution — that is circular reasoning.
6. **Three uncertainty configs to run**: (A) demand-only, (B) renewable-only, (C) combined. Isolating (B) is a core contribution.

## Critical DON'Ts

- **DON'T validate by sampling from the fitted distribution.** Validation must use historical out-of-sample real data only.
- **DON'T mix Jeju into mainland wind.** Mainland only.
- **DON'T use KPG 193 demand profile for variance estimation.** Variance comes from KPX actuals. KPG profile is for UC dispatch only.
- **DON'T expand to 4 reserve categories.** Stay at 3-tier.
- **DON'T fit a single copula across all hours.** Fit per 6-hour time block.
- **DON'T touch the test set until final backtest.** Train on 2022–early 2023, validate hyperparams on late 2023, hold 2024 for the one final backtest run.
- **DON'T silently change methodology decisions.** If a step seems wrong, surface it before changing.

## Directory Layout

```
project/
├── data/
│   ├── raw/                  # KPX dumps, KPG 193 files (read-only)
│   ├── processed/            # cleaned series, STL output
│   └── splits/               # train/val/test indices (commit once, never recompute)
├── src/
│   ├── 01_preprocess.py
│   ├── 02_stl.py
│   ├── 03_demand_err.py
│   ├── 04_marginals.jl
│   ├── 05_copula.jl
│   ├── 06_montecarlo.jl
│   ├── 07_reserve.jl
│   └── 08_backtest.jl
├── results/
│   ├── reserves/             # CSVs handed off to UC repo
│   ├── backtest/             # Kupiec, CC, ES, coverage
│   └── figures/              # for slides
├── Reserve_Sizing_Methodology.md
└── CLAUDE.md                 # this file
```

## Implementation Order

Build sequentially. Each step writes outputs the next step reads. Do not skip ahead.

### 1. Data ingest — `01_preprocess.py`
- Inputs: KPX raw (PV province-level hourly, wind mainland hourly, demand 1h actual + 5min actual & forecast)
- Operations: PV sunrise/sunset clip → 0, sum across provinces; wind mainland only; demand keep both granularities
- Output: `data/processed/{pv,wind,demand_1h,demand_5min}.parquet`

### 2. STL — `02_stl.py`
- Tool: `statsmodels.tsa.seasonal.STL`, period=24, robust=True
- Optional yearly: two-stage with outer period=8760
- Also produce climatology baseline residual for sanity check (§3.1.4 of methodology)
- Output: `data/processed/{pv,wind}_remainder.parquet`, `data/processed/{pv,wind}_clim_residual.parquet`

### 3. Demand forecast error — `03_demand_err.py`
- $e_D(t) = D_{\text{actual}}(t) - D_{\text{forecast}}(t)$ at 5-min
- Aggregate to 10-min and 60-min averages
- Output: `data/processed/demand_err_{5,10,60}min.parquet`

### 4. Train/test split
- Default: train 2022.01–2023.06, val 2023.07–2023.12, test 2024.*
- If data shorter: train+val 2022–2023, test 2024
- Save indices to `data/splits/`. Never recompute.

### 5. Marginal fitting — `04_marginals.jl`
- For each variable in $\{e_D^{60}, e_{PV}, e_W\}$ × each 6h block:
  - Q-Q plot, Shapiro-Wilk, excess kurtosis
  - Fit normal, Student-t, empirical CDF
  - Select by AIC (default Student-t)
- Repeat for 10-min versions where needed (Fast tier)
- Output: `results/marginals/{var}_block{1..4}_{60,10}min.json`

### 6. Copula — `05_copula.jl`
- `Copulas.jl`: Student-t copula per 6h block
- Estimate correlation matrix R and df $\nu_{\text{cop}}$
- Compare with Gaussian copula (log-likelihood, Kendall's τ)
- Output: `results/copulas/block{1..4}_{60,10}min.json`

### 7. Monte Carlo — `06_montecarlo.jl`
- Per block: sample N=10,000 from copula
- Inverse marginal CDF → $(e_D, e_{PV}, e_W)$ samples
- $\text{NetLoadUnc} = e_D - e_{PV} - e_W$
- Save empirical distribution per (block, time scale)
- Output: `results/distributions/netloadunc_block{1..4}_{60,10}min.parquet`

### 8. Reserve schedule — `07_reserve.jl`
- For each α in {0.68, 0.90, 0.95, 0.99, 0.997}:
  - For each uncertainty config in {A demand-only, B renewable-only, C combined}:
    - Compute hourly $R_{\text{fast,up/dn}}(t)$, $R_{\text{slow,up/dn}}(t)$
- Output: `results/reserves/reserve_alpha{α}_config{A,B,C}.csv` with columns:
  ```
  hour, fast_up_MW, fast_dn_MW, slow_up_MW, slow_dn_MW
  ```
- **This CSV is the handoff to the UC repo.**

### 9. Backtest — `08_backtest.jl`
- For each (α, config):
  - Read test-period actuals (real data — not synthetic)
  - For each hour: compare actual NetLoadUnc to reserve
  - Compute: coverage rate, Kupiec LR + p-value, Christoffersen LR + p-value, ES
- Output: `results/backtest/metrics_alpha{α}_config{A,B,C}.csv`
- Plots: `results/figures/{coverage_vs_alpha, es_vs_alpha, ucurve, reserve_hourly}.{pdf,png}`

## Output Hand-off to UC Repo

Per (α, config) combination, one CSV in `results/reserves/`:
```
hour, fast_up_MW, fast_dn_MW, slow_up_MW, slow_dn_MW
1,    ...,        ...,        ...,        ...
...
24,   ...,        ...,        ...,        ...
```

Plus metadata JSON per CSV with: α, train/test dates, copula params summary, marginal fit diagnostics.

## Tooling

- **Python**: pandas, numpy, statsmodels (STL), scipy.stats (Q-Q, distribution fitting, Kupiec math), matplotlib, pyarrow
- **Julia**: JuMP (UC side), Distributions.jl, Copulas.jl, DataFrames.jl, CSV.jl, StatsBase.jl
- **R** (optional): native `stl()` if statsmodels misbehaves on yearly cycle

Mixed Python + Julia is fine — exchange via Parquet or CSV. Prefer Parquet for large numeric arrays, CSV for handoff to UC.

## Decision Surfacing Protocol

When a question arises that isn't resolved in this file or `Reserve_Sizing_Methodology.md`:
1. State the question explicitly with the options identified.
2. State the trade-off in one sentence per option.
3. Wait for user confirmation. Do not pick silently.

Grade-sensitive project — methodological choices must be defensible, not just functional.
