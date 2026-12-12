# ProjectA

ProjectA is the futures research system at 00Capital. Its main result is a negative one. A gold futures strategy with a 2.27 backtest Sharpe turned out to owe almost all of its profit to a fill assumption, not to its signal. The validation framework I wrote after that post-mortem now screens every new idea.

Status: paper-traded research. No live capital.

## v1: COMEX gold futures

**Signal.** Daily bars, two factors picked by information-coefficient screening: CFTC Commitments of Traders commercial-hedger positioning and US Dollar Index (DXY) momentum. Enter when the combined score clears a threshold; hold 3 to 10 days.

**Apparatus.** Each piece sat behind a feature flag:
- Hidden Markov Model regime classifier, refit inside every walk-forward window so it never sees the future, with a stability check
- Regime-based exits, trailing stops and partial profit-taking
- Kelly sizing under a CVaR constraint
- An economic-calendar blackout filter
- A 7-rule prop-firm risk rulebook: position limits, daily loss limit, trailing drawdown, consistency cap and CVaR

**Components that failed their walk-forward gates and were switched off:** a gold/SPY ratio factor, a variance-risk-premium sizing tilt, regime-conditional factor weights, and an intraday pullback-entry layer (every variant lost money, because pullback entries fight a positioning-horizon signal).

**Data bug worth mentioning.** The COT parser let the Micro Gold row overwrite the commercial net position for the full-size contract. Fixed with a COMEX gold row filter.

## What validation found

The headline numbers looked strong: Sharpe 2.27 in backtest, a mean walk-forward out-of-sample Sharpe of 1.41 with 13 of 16 windows positive, and it survived doubled transaction costs.

A P&L decomposition said otherwise. Of $6,108 net backtest P&L, $6,521 came from an assumed VWAP-pullback ladder fill in the execution model. The signal's own timing contributed roughly nothing.

Three independent checks agreed:

| Test | Result |
|---|---|
| Monte Carlo permutation test, 10,000 draws | p = 0.205 (gate is p < 0.05) |
| Intraday fill simulation | No deployable edge |
| Walk-forward with honest next-open fills | Sharpe 0.14 |

The root cause was process, not the signal. I built and validated expensive machinery (HMM, dynamic exits, Kelly sizing, calendar filters) on top of an execution assumption nobody had checked. v1 is archived as a documented null result and still paper trades under honest fills as a live check.

## The framework that came out of it

Six stages, cheapest and harshest first. A strategy has to pass each gate before anything is added.

| Stage | What happens | Gate |
|---|---|---|
| 0. Belief | Write the economic mechanism in plain English before any code | Defensible without pointing at a backtest |
| 1. Raw signal | Simplest long/flat form, honest next-open fills, permutation test with 10,000+ draws | p < 0.05 and gross P&L at least 2–3x realistic costs. Fail means retire, no retrofitting |
| 2. Sensitivity | Horizons of 1, 5, 10 and 20 days; size 1x, 2x, 4x; costs doubled | The edge survives some horizon and cost regime |
| 3. Apparatus | Add components in groups behind flags, each walk-forward tested against the stage 2 baseline | Out-of-sample Sharpe improves, survives 2x costs, worst window not materially worse |
| 4. Full suite | Walk-forward, Monte Carlo on the full strategy, cost break-even, parameter grid | All pass on honest fills |
| 5. Paper | Live execution matches the validated model | By construction |

Promotion standard: out-of-sample Sharpe above 1.0, survives 2x costs, max drawdown under 15%.

The core rule: never validate against an execution model you haven't justified on its own.

## v2: CME crypto futures (current)

- Micro Bitcoin (MBT) and Micro Ether (MET), using Databento data.
- Price/volume microstructure and seasonality only. Perpetual-swap funding effects don't apply to CME futures, so they're excluded.
- CME daily bars are bucketed at UTC midnight rather than by trading session, so anything about session boundaries has to be built from hourly bars.
- Candidate 1, overnight session drift (long from the US close to the US open with a trend filter), failed stage 1: permutation p = 0.31 and gross P&L only 0.99x costs. It was retired in days rather than months.

## Engineering

| Part | Detail |
|---|---|
| Language | Python, with a 588-test pytest suite (as of July 2026) |
| Deployment | AWS EC2 (Ubuntu); GitHub Actions deploys on every push to main |
| Schedule | Paper run every weekday after the close, daily email briefing |
| Monitoring | Streamlit dashboard, Telegram trade and signal alerts |
| Execution design | Semi-automated: signals are automatic, orders are placed by hand through Rithmic to meet prop-firm rules; a flag switches paper and live |
| Data | Databento, Polygon, FRED, CFTC COT reports |
| Development | Built with Claude Code as the main implementation partner |

The working system is private.
