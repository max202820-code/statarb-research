# Equity Statistical-Arbitrage Research Framework

A self-funded research framework for **statistical-arbitrage and market-microstructure
research on U.S. equities**. It screens a large universe of stocks for mean-reverting
relationships and evaluates candidate strategies with realistic, cost-aware historical
backtests.

This repository is a **sanitized, public subset** of a larger private research project.
Proprietary signal logic, parameter values, findings, and selected instrument lists are
intentionally omitted; what remains illustrates the engineering, data pipeline, and
validation methodology.

---

## What it does

1. **Universe & data ingestion** — Builds a clean, survivorship-aware panel of historical
   market data (trades, top-of-book quotes at second and minute resolution) for ~1,300 U.S.
   equities, normalizing for corporate actions (splits, spinoffs, dividends → total return)
   and storing it as a columnar Parquet dataset. Data acquisition is **budget-capped by a
   persistent spend ledger**: every purchase is dry-run priced first, reserved against a hard
   cap before download (safe under concurrent workers), and reconciled after — realized costs
   have matched vendor dry-run quotes to the cent.

2. **Cointegration pre-screen** — Runs a statistical pre-filter (stationarity / cointegration
   tests with half-life estimation) across the candidate pair space. Results are cached and
   incrementally extended as the universe grows. Pre-filters are treated as **hypotheses, not
   assumptions**: control cohorts from the rejected population are periodically re-scored to
   measure how much selection information the filter actually carries.

3. **Cost-aware backtesting** — Evaluates candidates with a walk-forward backtest that models
   realistic execution: bid/ask spreads, maker/taker economics, session-boundary policies
   (tested as paired A/B variants against matched control cohorts), and out-of-sample (OOS)
   performance separation. Full per-trade capture (entry/exit timestamps, spread context) is
   retained at scale for lifecycle analytics.

4. **Selection & ranking** — Aggregates per-candidate statistics (risk-adjusted return, trade
   count, sub-period stability) and applies quality gates to separate durable candidates from
   small-sample artifacts. Statistics are stratified by trade count to control for
   luck-regression in low-sample candidates.

## Distributed execution at scale

Recent work scaled the screen from tens of thousands to **hundreds of thousands of candidate
pairs** by running the walk-forward engine on a small fleet of preemptible cloud instances:

- **Deterministic work partitioning** — the candidate space is sliced into fixed-size numbered
  work units; any node can be assigned any contiguous range, so fleets of heterogeneous
  machines never need a coordinator or a job queue.
- **Preemption-proof by construction** — results append per candidate; a preempted node
  resumes mid-unit at the exact pair where it stopped. Spot interruptions cost minutes, not
  work. (Across one weekend run, multiple preemptions were absorbed with zero data loss.)
- **Live reassignment without restarts** — each node re-reads its assigned range from instance
  metadata between work units, so load can be rebalanced across the fleet mid-run with a
  one-line metadata update.
- **Clone-and-go provisioning** — new nodes boot from a disk image of a proven worker
  (data, caches, and environment included) and begin scoring within minutes; an idempotent
  startup script self-heals after every reboot.
- **Self-terminating** — each node uploads completed work units with integrity sentinels to
  shared storage and powers itself off when its range is complete.
- **Continuous verification** — cloud output is spot-checked against the local engine for
  **bit-identical replication**, and every work unit passes distribution-fingerprint QA
  (schema, duplicate, range, and policy-compliance checks) before consolidation.

## Why it needs serious compute

The backtest is **embarrassingly parallel but memory-heavy**: each worker holds large
precomputed feature panels in memory (multiple GB per worker), so throughput is bounded by
how many workers fit in RAM. Worker pools are RAM-aware (cold-cache phases run at reduced
width to avoid OOM, then widen once caches are hot), and feature data is staged in object
storage so nodes can share it.

## Tech stack

- **Python** (NumPy, pandas, SciPy, statsmodels)
- **Numba** for hot-path numerical kernels; optional **CuPy** GPU acceleration with a
  transparent NumPy CPU fallback
- **Apache Parquet / PyArrow** columnar storage; partitioned datasets
- **multiprocessing** spawn pools with RAM-aware worker auto-scaling and worker recycling
- Reproducible caching layer keyed by (instrument set, time window, policy fingerprint) so
  interrupted runs resume instead of recomputing — and so results from different rule
  vintages can never be silently mixed

## Methodology notes

- Strictly-causal, walk-forward evaluation — no look-ahead; train/validate windows are
  separated and performance is reported out-of-sample.
- Transaction costs (spread, fees, rebates) are modeled explicitly rather than assumed away.
- Selection emphasizes **stability across regimes and sub-periods** over peak in-sample
  Sharpe, to guard against overfitting on a small number of lucky pairs.
- **Falsification-first**: filters and gates are routinely tested against control cohorts
  drawn from the population they reject; policies are compared as paired A/B runs on
  identical candidate sets. Determinism is verified (identical inputs reproduce identical
  outputs to full float precision across machines).

## Status

Active personal research, self-funded. Not investment advice; no live-trading code,
parameter values, findings, or signal definitions are published here.
