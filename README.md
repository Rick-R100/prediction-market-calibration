# Prediction Market Calibration

Prediction markets price contracts as probabilities, but are those prices
well calibrated? This project tests whether resolved Kalshi binary markets
priced at p resolve "yes" about p% of the time. Using historical settled
markets, I take midpoint price snapshots at fixed horizons before close
(1, 7, and 30 days) and evaluate calibration with reliability diagrams,
Brier score, and logistic calibration slope and intercept, with Wilson
confidence intervals and event-clustered standard errors. I also test for
favorite-longshot bias, including whether any deviation survives trading
fees. Results are split by horizon, volume, and category. The write-up
documents data limitations, including selection bias in resolved markets,
thin liquidity, and non-independence across markets in the same event.

**Status:** In progress (target: mid-Jan 2027)

## Question
## Data
## Method
## Results
## Limitations
## Reproducing