# Equity Statistical-Arbitrage Research Framework

A self-funded research framework for **statistical-arbitrage and market-microstructure
research on U.S. equities**. It screens a large universe of stocks for mean-reverting
relationships and evaluates candidate strategies with realistic, cost-aware historical
backtests.

This repository is a **sanitized, public subset** of a larger private research project.
Proprietary signal logic, parameter values, and selected instrument lists are intentionally
omitted; what remains illustrates the engineering, data pipeline, and validation methodology.

---

## What it does

1. **Universe & data ingestion** — Builds a clean, survivorship-aware panel of historical
   market data (trades and top-of-book quotes) for ~1,300 U.S. equities, normalizing for
   corporate actions (splits, spinoffs, dividends → total return) and storing it as a
   columnar Parquet dataset.

2. **Cointegration pre-screen** — Runs a statistical pre-filter (stationarity / cointegration
   tests with half-life estimation) across the candidate pair space to find empirically
   mean-reverting relationships. Results are cached and incrementally extended as the
   universe grows.

3. **Cost-aware backtesting** — Evaluates surviving candidates with a walk-forward backtest
   that models realistic execution: bid/ask spreads, maker/taker economics, and
   out-of-sample (OOS) performance separation. Robustness is checked across sub-periods
   rather than a single in-sample fit.

4. **Selection & ranking** — Aggregates per-candidate statistics (risk-adjusted return,
   trade count, sub-period stability) and applies quality gates to separate durable
   candidates from small-sample artifacts.

## Why it needs serious compute

The backtest is **embarrassingly parallel but memory-heavy**: each worker holds large
precomputed feature panels in memory (multiple GB per worker), so throughput is bounded by
how many workers fit in RAM. A full screen scores on the order of **tens of thousands of
candidate pairs**, which is impractical on a laptop but completes in a day or two on a
high-core, high-RAM machine. The framework is designed to **burst onto cloud instances**
for a run and tear them down immediately afterward, with feature data staged in object
storage so multiple workers can share it.

## Tech stack

- **Python** (NumPy, pandas, SciPy, statsmodels)
- **Numba** for hot-path numerical kernels; optional **CuPy** GPU acceleration with a
  transparent NumPy CPU fallback
- **Apache Parquet / PyArrow** columnar storage; partitioned datasets
- **multiprocessing** spawn pools with RAM-aware worker auto-scaling and worker recycling
- Reproducible caching layer keyed by (instrument set, time window) so interrupted runs
  resume instead of recomputing

## Methodology notes

- Strictly-causal, walk-forward evaluation — no look-ahead; train/validate windows are
  separated and performance is reported out-of-sample.
- Transaction costs (spread, fees, rebates) are modeled explicitly rather than assumed away.
- Selection emphasizes **stability across regimes and sub-periods** over peak in-sample
  Sharpe, to guard against overfitting on a small number of lucky pairs.

## Status

Active personal research, self-funded. Not investment advice; no live-trading code,
parameter values, or signal definitions are published here.
