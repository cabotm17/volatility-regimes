# Nobody Sees the Storm Coming, Everyone Sees It Leave

**When is US stock market volatility predictable? Not "in calm vs. turbulent markets," but *where* in a turbulent episode you are.**

Individual research project done with the **Michigan Finance and Mathematics Society** (University of Michigan), December 2026. Author: Cabot.

📄 **Full paper:** [`paper/paper.pdf`](paper/paper.pdf) · 📓 **Analysis notebook:** [`notebook/volatility_by_phase.ipynb`](notebook/volatility_by_phase.ipynb) (runs top to bottom in Google Colab)

---

## TL;DR

- **Question.** Is S&P 500 volatility easier or harder to forecast when markets are turbulent than when they are calm?
- **Headline answer: no overall difference.** Over 8,000 out-of-sample forecasts from 1994 to 2026, turbulent and calm days are forecast about equally well once accuracy is measured fairly. Every 95% interval includes zero.
- **But that null result hides two opposite effects.** Splitting turbulence into phases shows that
  - the **onset** (first 5 days of a turbulent spell) is the *hardest* time to forecast, and the model does no better than a simple benchmark there, while
  - the **fading** phase is the *easiest* time of all, with errors about **45% lower than on calm days**.
  They roughly cancel, which is why the overall comparison shows nothing.
- **The fading result holds in all 9 robustness checks** (dropping 2008 or 2020, other VIX thresholds, other onset windows, and a regime definition that does not use the VIX at all).
- **A tempting extra finding mostly failed.** Adding the VIX to the model seems to help most at onset ("the market knew"), but most of that effect disappears when onset is defined without the VIX. It was largely an artifact of the labelling. That is reported as a negative result.

![Forecast error by phase relative to calm days](figures/phase_errors.png)

---

## Why this question is new

Most volatility research asks **how** to forecast volatility better. This project asks **when** forecasting works, and argues that the usual framing ("is volatility predictable in a crisis?") is the wrong question.

Three things make it more than a routine comparison:

1. **It shows that the obvious metric is misleading.** $R^2$ depends on how spread out volatility is within each regime. Here it says turbulent markets are *less* predictable at 1 day and *more* predictable at 22 days, while a fair, scale-free loss says there is no difference at either. A study using $R^2$ alone could reach either conclusion.
2. **It splits turbulence into phases** (onset, still rising, fading) and finds that the phases, not the regime, carry the result.
3. **It stress-tests its own most attractive result** (the VIX fixes onset) and shows that much of it comes from how onset was defined.

---

## Data

| Series | Source | Coverage |
|---|---|---|
| S&P 500 index (`^GSPC`) daily open, high, low, close | Yahoo Finance via `yfinance` | Jan 2, 1990 to Nov 20, 2026 (9,291 days) |
| VIX daily close | FRED, series `VIXCLS` | same period |

Both are free sources listed in the course data guide. After merging and removing days with no high–low range, 9,287 days remain. The first four years only train the model, so out-of-sample forecasts start January 14, 1994. A snapshot of the exact data used is in [`data/`](data/); the notebook downloads fresh copies when run.

---

## Method

### 1. Measuring daily volatility
The **Parkinson (1980) range estimator** uses each day's high and low:

$$\sigma^2_t = \frac{(\ln H_t - \ln L_t)^2}{4\ln 2}$$

*Why:* it is much less noisy than squared daily returns and needs only free daily data.

### 2. Forecasting model
The **HAR model** (Corsi, 2009) forecasts log variance over the next $h$ days from yesterday's, last week's and last month's average variance:

$$\log \bar\sigma^2_{t+1:t+h} = \beta_0 + \beta_d \log \sigma^2_t + \beta_w \log \bar\sigma^2_{t-4:t} + \beta_m \log \bar\sigma^2_{t-21:t} + \varepsilon$$

- Horizons: $h$ = 1, 5 and 22 trading days (a day, a week, a month).
- Re-estimated monthly on an expanding window, using only data known on the forecast date (no look-ahead).
- Benchmarks: a naive "next $h$ days look like the last $h$" forecast and an EWMA ($\lambda = 0.94$, RiskMetrics).

*Why HAR:* it is the standard, hard-to-beat benchmark. If the phase pattern shows up for the model practitioners actually use, it matters.

### 3. Defining regimes and phases
- **Turbulent** if the VIX closed above 25 on the forecast day, **calm** otherwise. The label uses only information known when the forecast is made.
- Turbulent days are split into:
  - **Onset:** the first 5 trading days of a turbulent spell.
  - **Still rising:** later in the spell, VIX higher than 5 days earlier.
  - **Fading:** later in the spell, VIX lower than 5 days earlier.

One-week sample: 6,753 calm days, 470 onset (from 164 separate spells), 474 still rising, 564 fading.

*Why define regimes from the VIX rather than realised volatility:* labelling regimes with the very quantity being forecast would bake the answer in. A realised-volatility definition is still tested as a robustness check.

### 4. Scoring forecasts fairly
- **Log error²** $= (\log \sigma^2_{\text{realised}} - \log \hat\sigma^2)^2$: a forecast 20% too high counts the same in calm and turbulent markets.
- **QLIKE**, which ranks forecasts correctly even when realised volatility is measured with noise (Patton, 2011).
- **95% confidence intervals** from a moving block bootstrap (22-day blocks, 1,000 resamples), because turbulent days cluster and ordinary standard errors would be too optimistic.

---

## Results

### Overall: no clear difference

| Horizon | $R^2$ calm | $R^2$ turb. | Log err² calm | Log err² turb. | Turb − calm, 95% CI | Clear? |
|---|---|---|---|---|---|---|
| 1 day | 0.32 | 0.25 | 0.748 | 0.729 | −0.086 to 0.055 | No |
| 5 days | 0.43 | 0.43 | 0.384 | 0.342 | −0.107 to 0.034 | No |
| 22 days | 0.35 | 0.42 | 0.370 | 0.313 | −0.149 to 0.057 | No |

### By phase: two effects that cancel (one week ahead)

| Phase | Days | $R^2$ | Log error² | QLIKE | HAR skill vs EWMA |
|---|---|---|---|---|---|
| Calm | 6,753 | 0.43 | 0.384 | 0.218 | 16% |
| **Onset** | 470 | **0.00** | **0.481** | 0.306 | **−2%** |
| Still rising | 474 | 0.55 | 0.361 | 0.204 | 9% |
| **Fading** | 564 | 0.51 | **0.210** | 0.113 | **51%** |

- **Fading vs calm:** −0.173 (95% CI −0.226 to −0.118). Clear at all three horizons.
- **Onset vs fading:** +0.271 (95% CI 0.142 to 0.411). Clear at all three horizons.
- **Onset vs calm:** higher at every horizon, but the intervals narrowly include zero, so this is suggestive rather than conclusive.

### Does the VIX fix onset? (share of HAR's error removed by adding log VIX²)

| Phase | 1 day | 1 week | 1 month |
|---|---|---|---|
| Calm | 6% | 11% | 9% |
| Onset | 18% | 18% | 6% |
| Still rising | 14% | 16% | 5% |
| Fading | 5% | 7% | 6% |

It looks like yes, but see alternative explanation 5 below.

---

## Robustness and alternative explanations

![Robustness of the phase results](figures/robustness.png)

| # | Alternative explanation | Test | Verdict |
|---|---|---|---|
| 1 | One crisis (2008 or 2020) drives it | Drop 2008–09; drop 2020; use only 2010 onward | Both phase results survive every time |
| 2 | The VIX > 25 threshold is arbitrary | Thresholds 20 and 30 | Same conclusions (weaker at 20, as expected) |
| 3 | The 5-day onset window is arbitrary | Onset = first 3 or first 10 days | Same conclusions |
| 4 | Fading is easy only because volatility mechanically mean-reverts | Compare HAR's edge over EWMA by phase | Partly true, but HAR's edge over EWMA is largest when fading (51% vs 16% on calm days), so HAR's multi-horizon structure specifically tracks the decay well |
| 5 | The VIX helps at onset only because onset is *defined* by the VIX | Define regimes and phases from past realised volatility instead | Phase results survive; **the VIX's extra gain at onset almost vanishes (13% vs 11%)**. Treated as a weak result |
| 6 | The volatility measure is noisy | Reasoning: Parkinson noise affects all regimes equally | Lowers all $R^2$ values, but should not create phase differences |

### Assumptions and why they are justified
- **VIX > 25 = turbulent.** The VIX closed above 25 on about 17% of days since 1990, so this marks genuinely unusual stress without leaving too few turbulent days to study. It is also a common practitioner cut-off, and results hold from 20 to 30.
- **Daily range-based volatility.** Free and far less noisy than squared returns; intraday data would be better but was not available for free over 30+ years.
- **Expanding-window monthly refits.** Mimics what a forecaster could have done in real time and prevents look-ahead.
- **22-day bootstrap blocks.** About one trading month, long enough to preserve volatility clustering.

---

## Limitations

- Onset has only ~470 days, so onset-vs-calm intervals are wide.
- One index (S&P 500). Single stocks or other markets may behave differently.
- One main model (HAR). A faster-reacting model, e.g. regime-switching (Hamilton, 1989), might do better at onset.
- Daily data only; intraday data would sharpen the volatility measure and the timing of onset.

## What this means

Volatility forecasts are least trustworthy in the first week of a turbulent spell, exactly when risk managers rely on them most, and most trustworthy as a crisis fades. A single "turbulent vs calm" accuracy number hides this. A natural next step is to test faster-reacting or jump-aware models specifically on onset days.

---

## Repository layout

```
.
├── README.md                     ← this file
├── paper/
│   ├── paper.pdf                 ← full write-up (8 pages)
│   └── paper.tex                 ← LaTeX source (compiles as-is in Overleaf)
├── notebook/
│   └── volatility_by_phase.ipynb ← all data download, analysis and robustness code
├── results/                      ← CSV output tables from the notebook run used in the paper
├── data/                         ← snapshot of the S&P 500 and VIX data used
├── figures/                      ← charts used in this README
├── docs/
│   ├── proposal.pdf / .tex       ← original research proposal
│   └── timeline.pdf / .tex       ← project plan and milestones
└── requirements.txt
```

### Results files
| File | Contents |
|---|---|
| `scores_by_regime_{1,5,22}d.csv` | Calm vs turbulent accuracy ($R^2$, log error², QLIKE) per horizon |
| `bootstrap_turbulent_vs_calm.csv` | Turbulent − calm differences with 95% bootstrap intervals |
| `scores_by_phase_{1,5,22}d.csv` | Accuracy by phase (calm, onset, still rising, fading) per horizon |
| `phase_tests.csv` | Phase differences with 95% bootstrap intervals |
| `vix_added_by_phase.csv` | Error reduction from adding the VIX to HAR, by phase |
| `robustness_checks.csv` | Overall comparison under alternative thresholds, definitions and samples |
| `phase_robustness.csv` | Phase results under the same alternatives |

## How to reproduce

1. Open [`notebook/volatility_by_phase.ipynb`](notebook/volatility_by_phase.ipynb) in [Google Colab](https://colab.research.google.com/) (File → Upload notebook).
2. Click **Runtime → Run all**. It downloads the data, runs every forecast and bootstrap, and saves the CSVs in `results/`. A full run takes a few minutes.

To run locally instead: `pip install -r requirements.txt`, then open the notebook in Jupyter.

## AI use

As the course encourages, I used Claude (Anthropic) throughout: to learn the background concepts, to brainstorm research questions, to write the analysis notebook, and to draft the paper and this README from my results. I chose the question and the phase-of-turbulence angle, ran the notebook myself in Colab, checked that the results matched, and reviewed the interpretation.

## References

- Andersen, T. G., & Bollerslev, T. (1998). Answering the skeptics: Yes, standard volatility models do provide accurate forecasts. *International Economic Review*, 39(4), 885–905.
- Blair, B. J., Poon, S.-H., & Taylor, S. J. (2001). Forecasting S&P 100 volatility: The incremental information content of implied volatilities and high-frequency index returns. *Journal of Econometrics*, 105(1), 5–26.
- Christensen, B. J., & Prabhala, N. R. (1998). The relation between implied and realized volatility. *Journal of Financial Economics*, 50(2), 125–150.
- Corsi, F. (2009). A simple approximate long-memory model of realized volatility. *Journal of Financial Econometrics*, 7(2), 174–196.
- Hamilton, J. D. (1989). A new approach to the economic analysis of nonstationary time series and the business cycle. *Econometrica*, 57(2), 357–384.
- J.P. Morgan/Reuters (1996). *RiskMetrics Technical Document*, 4th ed.
- Künsch, H. R. (1989). The jackknife and the bootstrap for general stationary observations. *Annals of Statistics*, 17(3), 1217–1241.
- Parkinson, M. (1980). The extreme value method for estimating the variance of the rate of return. *Journal of Business*, 53(1), 61–65.
- Patton, A. J. (2011). Volatility forecast comparison using imperfect volatility proxies. *Journal of Econometrics*, 160(1), 246–256.
