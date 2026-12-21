# Is Volatility More Predictable When Markets Are Turbulent?

An out-of-sample study of S&P 500 volatility forecasting across market regimes, done as research with the **Michigan Finance and Mathematics Society** (University of Michigan).

**Question.** Are volatility forecasts more or less accurate in turbulent markets than in calm ones, and which part of a turbulent episode (its onset, its peak, or its decay) drives the answer?

**Answer, in short.** Taken as a whole, turbulent markets are **not** measurably easier or harder to forecast than calm ones: at every horizon the 95% block-bootstrap interval for the difference includes zero. That null hides two opposite effects. **Fading turbulence is the easiest regime to forecast**, with 45% lower 1-week error than calm days, and **the onset of turbulence is the hardest**, with 2.3× the error of the fading phase. Both phase results hold at all three horizons and in all nine robustness checks. Adding the VIX to the model helps most at onset for 1-day and 1-week forecasts.

![Forecast error by phase](figures/error_by_phase.png)

---

## Contents

- [Motivation](#motivation)
- [Data](#data)
- [Methodology](#methodology)
- [Results](#results)
- [How to run](#how-to-run)
- [Repository layout](#repository-layout)
- [Limitations](#limitations)
- [Future work](#future-work)
- [References](#references)

---

## Motivation

Volatility forecasts drive option pricing, risk limits (VaR), position sizing and margin. It is often claimed that volatility is "easier to predict" in crises because it is persistent and mean-reverting. But a naive check using R² within each regime is biased: turbulent periods have a much wider spread of volatility, so R² rises mechanically even when forecasts are no better. This project measures predictability with **scale-free losses** and **cluster-robust error bars**, then splits turbulent spells into phases to explain *where* any difference comes from.

## Data

| Series | Source | Use |
|---|---|---|
| S&P 500 daily open, high, low, close (`^GSPC`) | Yahoo Finance via `yfinance` | Daily variance (Parkinson estimator) |
| CBOE VIX daily close | FRED `VIXCLS` (fallback: Yahoo `^VIX`) | Regime labels; HAR-X regressor |

The sample runs from January 1990 (the start of the VIX) to the most recent close. Data is downloaded on first run and cached locally in `data/` (not committed).

## Methodology

**1. Measuring volatility.** Daily variance uses the Parkinson (1980) high-low estimator:

$$\sigma^2_t = \frac{(\ln H_t - \ln L_t)^2}{4\ln 2}$$

which is roughly five times more efficient than squared close-to-close returns for a driftless Brownian motion.

**2. Forecasting.** The target at horizon $h \in \{1, 5, 22\}$ trading days is the log of average variance over days $t+1,\dots,t+h$. The model is HAR (Corsi, 2009):

$$\log \bar\sigma^2_{t+1:t+h} = \beta_0 + \beta_d \log \sigma^2_t + \beta_w \log \bar\sigma^2_{t-4:t} + \beta_m \log \bar\sigma^2_{t-21:t} + \varepsilon_{t+h}$$

- Estimated by OLS on an **expanding window**, refit every 22 trading days, after a 1,000-day burn-in.
- **Strictly out of sample:** training uses only rows whose $h$-day target window had closed before the forecast date.
- Benchmarks: **naive** (last $h$ days' average variance) and **EWMA** (RiskMetrics, λ = 0.94).
- **HAR-X** adds log VIX² (converted to daily variance) as a forward-looking regressor.

**3. Regimes and phases.** A day is *turbulent* if the VIX closed above 25. Turbulent spells are split into phases, using only information available at the close of day $t$:

| Phase | Rule |
|---|---|
| Calm | VIX ≤ 25 |
| Onset | first 5 days of a turbulent spell |
| Still rising | later in the spell, VIX above its level 5 days earlier |
| Fading | later in the spell, VIX below its level 5 days earlier |

A VIX-free alternative labels a day turbulent when the past month's realized variance is in the top 20% of its expanding history.

**4. Scoring.**
- **Log squared error**, $(\log\sigma^2 - \widehat{\log\sigma^2})^2$: a 20% miss costs the same in any regime.
- **QLIKE** (Patton, 2011), $\frac{\sigma^2}{\hat\sigma^2} - \ln\frac{\sigma^2}{\hat\sigma^2} - 1$, robust to noise in the volatility proxy. Log forecasts are mapped to variance with the lognormal correction $e^{\hat y + s^2/2}$.
- **R²** is reported only to show how it can mislead across regimes.

**5. Inference.** Differences in mean loss (turbulent − calm, and between phases) get 95% intervals from a **moving-block bootstrap** (22-day blocks, 1,000 draws), which preserves volatility clustering. A difference is reported only when the interval excludes zero.

**6. Robustness.** VIX thresholds of 20, 30 and 35; the VIX-free regime definition; onset windows of 3 and 10 days; and excluding 2008–09, excluding 2020, or using 2010 onward only.

## Results

All numbers below come from the notebook run on data through **18 Dec 2026**: 9,310 trading days, and about 8,280 out-of-sample forecasts per horizon starting January 1994. The full tables are in [`results/`](results/). In this run FRED refused the download, so the VIX came from the Yahoo `^VIX` fallback (same CBOE index).

### 1. Turbulent vs calm: no clear difference

HAR log error² by regime and horizon (lower = more predictable):

| Horizon | Calm | Turbulent | Turbulent − calm | 95% block-bootstrap CI |
|---|---|---|---|---|
| 1 day | 0.748 | 0.734 | −0.014 | [−0.081, 0.062] |
| 5 days | 0.385 | 0.345 | −0.039 | [−0.107, 0.034] |
| 22 days | 0.373 | 0.314 | −0.060 | [−0.152, 0.054] |

The point estimates lean toward turbulence being *more* predictable, but no interval excludes zero, for log error² or for QLIKE. The same "no clear difference" verdict holds in 6 of 7 robustness checks: VIX thresholds of 20, 30 and 35, the VIX-free definition, excluding 2008–09, and 2010 onward. The exception is excluding 2020, where turbulent days become significantly easier to forecast.

### 2. The scoring trap: R² can point the wrong way

| Horizon | R², calm | R², turbulent | Log error², calm | Log error², turbulent |
|---|---|---|---|---|
| 1 day | **0.319** | 0.252 | 0.748 | **0.734** |
| 22 days | 0.348 | **0.419** | 0.373 | **0.314** |

At the 1-day horizon R² says calm markets are easier to forecast, while both scale-free losses say turbulent ones are slightly easier. At 22 days R² flips. R² mixes forecast accuracy with how spread out volatility is inside each regime, which is why this study scores with log error² and QLIKE.

### 3. The phase split explains the null

HAR log error² at the 5-day horizon, with differences tested by block bootstrap:

| Phase | Days | Log error² | QLIKE | HAR skill vs naive |
|---|---|---|---|---|
| Calm | 6,768 | 0.385 | 0.218 | 18.7% |
| Turbulent: onset | 477 | **0.486** | 0.308 | 11.3% |
| Turbulent: still rising | 475 | 0.361 | 0.203 | −8.1% |
| Turbulent: fading | 564 | **0.213** | 0.113 | 34.2% |

- **Fading − calm** is negative and significant at every horizon (5-day: −0.172, 95% CI [−0.224, −0.115]). Decaying volatility follows the mean-reverting path that HAR's long-memory structure is built to capture.
- **Onset − fading** is positive and significant at every horizon (5-day: +0.274, CI [+0.152, +0.413]).
- **Onset − calm** is positive at every horizon but not significant, because onsets are rare.
- At onset, HAR also loses to the simple EWMA benchmark at 1-day and 5-day horizons (skill −7.9% and −1.8%), so a backward-looking model reacts late to a new shock.

**Robustness.** Both phase results keep their sign with intervals excluding zero in all nine checks: excluding 2008–09, excluding 2020, 2010 onward, VIX thresholds of 20 and 30, onset windows of 3 and 10 days, and the VIX-free regime definition.

### 4. Does the forward-looking VIX fix onset?

Share of HAR's log error² removed by adding log VIX² (HAR-X):

| Horizon | Calm | Onset | Still rising | Fading |
|---|---|---|---|---|
| 1 day | 6.1% | **17.5%** | 13.9% | 4.7% |
| 5 days | 10.5% | **18.2%** | 15.7% | 7.5% |
| 22 days | 9.3% | 6.3% | 5.2% | 6.2% |

At 1-day and 5-day horizons the VIX helps most at onset, consistent with the options market pricing a shock before it shows up in realized volatility. At 22 days the onset advantage disappears. Under the VIX-free regime labels, the 5-day onset gain shrinks to 12.4% against 11.1% on calm days. Part of the headline gain therefore comes from defining onset with the VIX itself.

![S&P 500 realized volatility and the VIX](figures/volatility_vs_vix.png)

## How to run

```bash
git clone https://github.com/cabotm17/volatility-regimes.git
cd volatility-regimes
python -m venv .venv && source .venv/bin/activate   # optional
pip install -r requirements.txt
jupyter lab volatility_regimes.ipynb                # then Run > Run All Cells
```

Or headless:

```bash
jupyter nbconvert --to notebook --execute volatility_regimes.ipynb --output volatility_regimes.ipynb
```

The first run downloads the data (Yahoo Finance occasionally rate-limits; if so, wait a minute and re-run). It also runs in **Google Colab**: upload the notebook and choose *Runtime → Run all*. All settings (VIX threshold, horizons, refit frequency, bootstrap draws, seed) are in the first code cell.

## Repository layout

```
.
├── volatility_regimes.ipynb   # full analysis, with outputs
├── figures/                   # charts used in this README
├── results/                   # every result table as CSV
├── requirements.txt
└── data/                      # created on first run (git-ignored)
```

## Limitations

- **One index, one proxy.** Results are for the S&P 500 using Parkinson variance; intraday realized variance or other asset classes may differ.
- **The VIX is both a label and a predictor** in the main specification. The VIX-free robustness row addresses this but does not eliminate it.
- **Turbulent onsets are rare**, so phase-level intervals are wide.
- **HAR is linear in logs** and has constant coefficients across regimes.

## Future work

- Replace the Parkinson proxy with 5-minute realized variance.
- Compare against GARCH, GJR-GARCH and Markov regime-switching HAR.
- Formal Diebold–Mariano / model-confidence-set tests across forecasters.
- Extend to other indices, single stocks and FX.

## References

- Corsi, F. (2009). A simple approximate long-memory model of realized volatility. *Journal of Financial Econometrics*, 7(2), 174–196.
- Parkinson, M. (1980). The extreme value method for estimating the variance of the rate of return. *Journal of Business*, 53(1), 61–65.
- Patton, A. J. (2011). Volatility forecast comparison using imperfect volatility proxies. *Journal of Econometrics*, 160(1), 246–256.
- J.P. Morgan/Reuters (1996). *RiskMetrics — Technical Document*, 4th ed.
- Künsch, H. R. (1989). The jackknife and the bootstrap for general stationary observations. *Annals of Statistics*, 17(3), 1217–1241.
