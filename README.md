# HRT AlgoArena

Our entry to the Waterloo HRT AlgoArena (submitted as "QUANTT"). 3rd place, in-sample Sharpe 3.63 over 10,000 sessions.

![In-sample PnL](backtest.png)

Each session is a synthetic stock over 100 bars with company headlines. Given bars 0-49 and their headlines, predict the market-adjusted return from bar 49 to 59. Positions are sized by the prediction and scored on Sharpe.

What the model does:

1. Parse each headline into company, industry and a normalized news type (numbers, regions, partners and products stripped).
2. Drop the outsider: each session has several companies from one industry plus one from another.
3. Regress vol-normalized bar returns on an 11-bar impact profile per news type.
4. The traded company isn't labelled, so weight each candidate by how well its implied news path fits the price path.
5. Predict the remaining news impact over bars 50-59, plus mean reversion of the move the news doesn't explain.
6. Size as E[r] / (var + E[r]^2), with Parkinson vol, to maximize Sharpe rather than PnL.

In-sample: Sharpe 3.63, correlation 0.23 with realized returns, non-zero prediction in every session.

The harness (`sessions.py`) and data were provided by HRT and aren't included, so the notebook shows the method but won't run on its own.

## Background

- Tetlock (2007), Giving Content to Investor Sentiment: The Role of Media in the Stock Market. JF.
- Parkinson (1980), The Extreme Value Method for Estimating the Variance of the Rate of Return. J. Business.
- Bailey and López de Prado (2014), The Deflated Sharpe Ratio. JPM. The 3.63 is in-sample, so it overstates what the model would earn on new sessions.
