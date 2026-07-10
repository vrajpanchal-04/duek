# Duek — A Quantitative Research Program in Cryptocurrency Perpetual Futures

**Independent research project · Dec 2025 – present · Vraj Panchal, BSc Physics, University of Calgary**

Duek is a genetic-algorithm-optimized trading research system for BTC/USDT perpetual futures, built and validated over ~7 months: from a compounding-geometry hypothesis, through large-scale GA search and walk-forward validation, to a live deployment on KuCoin Futures — and, most importantly, to an honest negative result that redirected the research program.

This repository is the map. Each component of the program lives in its own repository, documented to be read end-to-end.

---

## The one-paragraph summary

I asked whether a fixed reward-risk geometry derived from the golden ratio (RR = 233:144 ≈ φ), combined with Kelly-criterion position sizing and GA-searched entry rules, could produce a durable edge in BTC perpetual futures after realistic execution costs. After ~17,760 GA evaluations per run across five entry-strategy families, on 6.4 years of 1-minute data (3.4M+ bars), the answer under walk-forward validation was **no**: in-sample edges did not survive out-of-sample, with train win rates of 50–55% collapsing to 31–43% on held-out years. The geometry and risk framework are sound; the entry signals were the illusion. The program has since pivoted to **regime detection and conditional filtering** — identifying *when not to trade* rather than searching for universal entry rules.

## System architecture

```mermaid
flowchart LR
    subgraph DATA["Data layer"]
        A[BTC/USDT PERP 1m OHLCV<br/>3.4M+ bars, 2020–2026] --> B[Resampler<br/>15m signal TF / 1h bias TF]
        B --> C[Indicator banks<br/>precomputed parameter grids]
    end
    subgraph SEARCH["Optimization layer"]
        C --> D[GA optimizer<br/>11-gene chromosome<br/>5 strategy families<br/>74 gens × 80 pop × 3 seeds]
        D --> E[Per-generation checkpointing<br/>top-8 genomes serialized]
    end
    subgraph VALID["Validation layer"]
        E --> F[Walk-forward protocol<br/>2y train / 1y test, rolling]
        F --> G[Bootstrap CIs on trade outcomes<br/>multiple-testing awareness]
        G --> H{Survives OOS?}
    end
    subgraph LIVE["Deployment layer"]
        H -->|frozen genome| I[Live engine<br/>KuCoin Futures API<br/>DigitalOcean 24/7]
        I --> J[LLaMA 3.2 monitoring agent<br/>anomaly detection + audit logs]
    end
    H -->|"No (key finding)"| K[Regime research<br/>6-regime segmentation<br/>conditional filtering]
```

## The repositories

| Repo | What it contains | Status |
|---|---|---|
| [`duek-phi-geometry`](https://github.com/vrajpanchal-04/duek-phi-geometry) | The mathematical foundation: golden-step compounding equation, closed-form φ-Kelly sizing (19.098%), break-even win-rate derivations | Published |
| [`duek-backtest-engine`](https://github.com/vrajpanchal-04/duek-backtest-engine) | Execution-realistic backtesting: taker fees + slippage modeling, adverse-first intrabar resolution, indicator-bank precomputation, and two post-mortems on subtle bugs that inflate backtests | In progress |
| [`duek-ga-optimizer`](https://github.com/vrajpanchal-04/duek-ga-optimizer) | The GA program: chromosome design, fitness function, constraint handling, crash-resilient checkpointing | In progress |
| [`duek-walkforward-validation`](https://github.com/vrajpanchal-04/duek-walkforward-validation) | The validation protocol and the central negative result, with full fold tables | Published |
| [`duek-regime-analysis`](https://github.com/vrajpanchal-04/duek-regime-analysis) | Six-regime segmentation of the full dataset; the active research direction | In progress |
| [`duek-live-deployment`](https://github.com/vrajpanchal-04/duek-live-deployment) | Production architecture, monitoring agent, operational post-mortems | In progress |

## Key findings (honest version)

1. **Under fixed RR = 1.618 with taker execution on OHLCV-only signals, the constraint set {WR ≥ 57%, 120–200 trades/yr} is not achievable in the tested search space.** Out-of-sample win rates at that trade frequency cluster at 44–47%, with bootstrap 95% CIs that do not plausibly reach 57%.
2. **Walk-forward validation is not optional.** Every strategy family that looked strong in-sample degraded out-of-sample; a rolling 2y-train/1y-test protocol exposed this immediately where single-split backtests did not.
3. **Execution modeling dominates small edges.** With small stop distances, per-trade cost in R-units is large enough to erase apparent edges; two implementation bugs (silent leverage-cap clipping of position sizing; win-rate inflation via intrabar trailing-stop clipping) each produced illusory improvements before being caught.
4. **Failure clusters by regime.** Catastrophic out-of-sample folds are not uniformly distributed — they concentrate in identifiable volatility/trend regimes, which motivates the current research direction: regime-conditional trade filtering rather than entry-signal search.

## Current research direction

Regime detection and avoidance: six-regime segmentation (trend × volatility) of the full dataset, decorrelation of co-dependent market variables via eigen-decomposition, and conditional filters (e.g., funding-rate crowding) evaluated under the same walk-forward discipline that falsified the entry-signal hypothesis. Live forward replication of a funding-crowding filter is in progress; no performance claims will be published until it completes.

## Methodology influences

White's Reality Check for data-snooping bias; Bailey & López de Prado on backtest overfitting and deflated performance metrics. The validation protocol in this program exists because the literature predicted exactly the failure mode I then observed.

## Transparency

- Architecture, research design, hypothesis formulation, and validation decisions are mine. Implementation was AI-assisted (modern development workflow); every result table in these repositories comes from runs I executed and logged.
- The live trading record is small (deployment June 2026) and is reported as-is in `duek-live-deployment`. No forward-looking performance claims are made anywhere in this program.
- This is research, not investment advice.

## Contact

Vraj Panchal · vrajkamleshkumar.pan@ucalgary.ca · [LinkedIn](https://www.linkedin.com/in/vraj-panchal-6976a81ab/)
