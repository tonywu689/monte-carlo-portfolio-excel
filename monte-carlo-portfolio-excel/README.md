# Monte Carlo Portfolio Simulator (Excel)

A spreadsheet-based Monte Carlo engine that models the range of possible 10-year outcomes for a lump-sum investment in the S&P 500, built entirely with native Excel formulas. No add-ins, no macros, no code required to run it.

Open the file, edit the blue input cells, and press `F9` to run a fresh set of simulated futures.

---

## Overview

A single historical return tells you what happened once. It says little about what could happen next. This model samples thousands of possible monthly return sequences from the S&P 500's long-run risk profile and compounds each one into a future portfolio value, producing a full distribution of outcomes instead of a single point forecast.

The output answers questions a point forecast cannot:

- What is the spread between a good decade and a bad one?
- How likely is it that I end up with less than I put in?
- How deep could the drawdowns get along the way?
- What does the bottom 5% of outcomes actually look like?

## Model Inputs

The simulation is driven by the long-run statistics of SPY (the SPDR S&P 500 ETF).

| Parameter | Value | Source |
|---|---|---|
| Annual return (CAGR) | 10.32% | SPY 30-year stats, as of May 2026 |
| Annual volatility | 15.33% | SPY 30-year stats, as of May 2026 |
| Initial investment | $10,000 | Input |
| Horizon | 10 years | Input |
| Step size | Monthly (12 / year) | Input |
| Simulations | 150 paths | Built into the grid |

Source: lazyportfolioetf.com, SPDR S&P 500 (SPY) historical returns. Swap in your own return and volatility assumptions by editing the blue cells on the `Inputs` tab.

## Methodology

1. Convert the annual return and volatility into monthly figures. Monthly volatility is the annual figure divided by the square root of 12.
2. Adjust the monthly mean for volatility drag so the median path tracks the target CAGR while the mean sits above it, the way real compounding works.
3. For each of the 150 simulations, draw 120 monthly returns from a normal distribution and compound them month over month from the starting balance.
4. Read the ending values, the per-period percentiles, and the worst peak-to-trough drawdown of every path.
5. Summarize the full distribution into risk metrics.

Each return draw uses `NORMSINV(RAND())`, the inverse normal of a uniform random number, which is the standard way to pull a normally distributed sample in a spreadsheet.

## Risk Metrics

| Metric | Meaning |
|---|---|
| Mean / median ending value | Center of the outcome distribution |
| 5th / 95th percentile | The realistic floor and ceiling |
| Value at Risk (95%) | Ending value at the 5th percentile |
| Conditional VaR | Average of the worst 5% of outcomes |
| Probability of loss | Share of paths ending below the starting balance |
| Max drawdown | Worst peak-to-trough drop, per path and worst case |

## Sample Results (10-Year Horizon, $10,000 start)

| Metric | Value |
|---|---|
| Mean ending value | ~$29,800 |
| Median ending value | ~$26,600 |
| 95th percentile ending | ~$58,300 |
| 5th percentile (95% VaR) | ~$11,950 |
| CVaR (mean of worst 5%) | ~$9,800 |
| Probability of loss | ~2.6% |
| Average max drawdown | ~-25.5% |
| Worst simulated drawdown | ~-63.9% |

The takeaway: a 10-year hold rarely ends underwater, but the path is violent. Even favorable runs pass through drawdowns of 25% or more, and the worst-case scenarios cut the portfolio by more than half before recovering. Wide dispersion in ending values is normal, not a model artifact.

Figures come from one representative run. Press `F9` and they will shift, which is the point of a stochastic model.

## Visual Outputs

### Simulated Portfolio Paths
![Monte Carlo Paths](outputs/monte_carlo_paths.png)

### Ending Value Distribution
![Ending Value Distribution](outputs/ending_value_distribution.png)

### Probability Cone
![Probability Cone](outputs/probability_cone.png)

### Maximum Drawdown Distribution
![Drawdown Distribution](outputs/drawdown_distribution.png)

## Using the Excel File

| Tab | What it does |
|---|---|
| `Inputs` | Edit the blue cells. Everything downstream recalculates. |
| `Simulation` | The live grid. Each column is one simulated future, each row a month. |
| `Drawdown` | Tracks each path against its running peak to find the worst dip. |
| `Results` | The dashboard: metrics, percentile cone, histograms, and charts. |

Press `F9` anywhere to roll a new set of 150 random paths and watch every metric and chart update. To run more paths for smoother percentiles, copy the last simulation column further right and extend the formula ranges, or raise the count and rebuild.

## Assumptions and Limitations

- Returns are modeled as normally distributed and independent month to month. Real markets have fatter tails and some autocorrelation, so extreme outcomes are slightly understated.
- No contributions, withdrawals, taxes, fees, or rebalancing.
- Volatility is held constant. Real volatility clusters and spikes in crises.
- Historical statistics are an assumption about the future, not a guarantee.

This is a transparency-first model. Every number is a visible formula you can trace, which matters more for learning and communication than squeezing out the last bit of statistical realism.

## How It Was Built

- Excel native functions only: `NORMSINV`, `RAND`, `PERCENTILE`, `COUNTIFS`, `AVERAGEIF`, `MAX`, `MIN`
- Charts rendered with the workbook's built-in chart engine
- Reference figures and PNG charts generated in Python (NumPy, matplotlib) from the same parameters

## License

MIT
