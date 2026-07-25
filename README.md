# CVaR Portfolio Optimization

## Non-parametric tail-risk estimation across asset classes

This project studies how the estimation of return tails affects portfolio construction. Instead of assuming returns follow a normal distribution, it uses kernel density estimation (KDE) to estimate Value-at-Risk and Conditional Value-at-Risk directly from historical data.

## Investment universe

The analysis uses five liquid ETFs representing different market exposures:

| Ticker | Exposure |
|---|---|
| VOO | U.S. equities |
| TLT | Long-term U.S. Treasuries |
| LQD | Investment-grade corporate bonds |
| IAU | Gold |
| VNQ | U.S. real estate |

The sample covers 2016 through November 2025 and includes several distinct regimes, including the COVID-19 shock, the subsequent risk-on period, and the inflation- and rate-driven drawdown of 2022–2023.

## Methodology

1. Download and clean adjusted market prices with `yfinance`.
2. Calculate daily log returns.
3. Estimate each asset’s return density with a Gaussian KDE.
4. Compare Silverman, Scott, leave-one-out cross-validation, and complexity-based bandwidth selection.
5. Estimate 95% VaR and CVaR from the left tail of each fitted density.
6. Examine how bandwidth choice changes tail-risk estimates and portfolio allocations.
7. Evaluate the resulting portfolios through historical backtests.

## Why bandwidth matters

KDE bandwidth controls the trade-off between a noisy distribution and an overly smooth one. Because CVaR depends on the far-left tail, small changes in bandwidth can materially change the estimated loss distribution and the portfolio selected by the optimizer.

## Repository contents

- [`CVaR Portfolio Optimization.ipynb`](./CVaR%20Portfolio%20Optimization.ipynb) — complete research workflow, results, and visualizations

## Running the analysis

```bash
pip install pandas numpy yfinance matplotlib scipy
```

Open the notebook in Jupyter or Google Colab and run the cells in order. Market data is downloaded at runtime.

## Skills demonstrated

`Python` · `Portfolio optimization` · `CVaR` · `Kernel density estimation` · `Tail risk` · `Backtesting`

## Limitations and next steps

Historical tail estimates are sensitive to the sample period and do not guarantee future performance. Extensions could include transaction costs, rolling re-estimation, explicit return targets, additional asset classes, and comparisons with parametric or scenario-based CVaR models.

