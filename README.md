# Pairs Trading Strategy (Intentionally Overfit)

A statistical arbitrage strategy using one-minute equity data from Databento across eight stock pairs. The strategy uses cointegration, rolling hedge ratios, and z-score-based mean reversion signals.

## Methodology
- Rolling regression and cointegration testing.
- 144,800 parameter trials to maximize historical net P&L.
- Next-bar execution with modeled commissions, slippage, bid-ask spreads, and short borrowing costs.
- Trade history with position sizes, entry and exit times, and net P&L.

## Objective
This project intentionally overfits historical data to explore the potential profitability of pairs trading under extensive parameter optimization. Trading signals use historical information, but parameter selection introduces hindsight bias.

Results are for research purposes and are not representative of expected live trading performance.
+$6.8k over 5 years of an unrelated dataset
+$28k over 3 year dataset for which the algorithm was overfit
