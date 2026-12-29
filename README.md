# Statistical Analysis of Intraday Failed Breakouts
Author Leo Liu
Status: Ongoing research

This project investigates the predictive power of intraday price action in predicting failed breakouts in equity markets. 


## Overview 
The project attempts to answer the question whether intraday price action contains predictive information of future returns in equity markets.
It is also a follow up research project to the paper from Swiss Finance Institute.

[Beat the Market: An Effective Intraday Momentum Strategy for S&P 500 ETF (SPY)](https://ssrn.com/abstract=4824172) by Carlo Zarattini, Andrew Aziz, and Andrea Barbon

Throughout this project we will develop a systematic framework for identifying breakout events, mathematically define price action predictors and study their distributional differences.
Particular attention will be given to velocity, acceleration, and the effect of intraday volatility normalization.

The Model development methodology involves ideas from distributional analysis, classification, backtesting, out of sample validation.


## Introduction

One of the assumptions of the efficient market hypothesis is that information is quickly reflected in the price of assets, however this does not hold in equity markets for a few reasons;
first, market participants rarely makes the most rational decisions(FOMO is real). Second, the accessibility of information differs across participants. Third, the rate at which information is acted upon differs between institutional investors and retail investors. 

These could be the reasons for observing the momentum effect in equity markets, where prices that move strongly in one direction often continue moving in that direction.
The paper demonstrates this effect through an momentum strategy that generated a 16X return over 16 years.

As impressive as the it already is, the strategy could be further improved by identifying false breakouts in advance and this is our goal.


## Overview of the paper's strategy

### 1. Construction of the Noise Area

As its name suggests, the noise area represents typical price movement throughout the day that is noisy and unpredictabble. Whenever price moves beyond this area, it is treated as a signal, that unusual buying or selling activity is present. 

#### 1.1 Historical Absolute Returns

Let:

- $d$ denote the current trading day.
- $t$ denote the time of day.
- $O_d$ denote the opening price of trading day $d$.
- $P_{d,t}$ denote the price at time $t$ on trading day $d$.
- $C_{d-1}$ denote the previous trading day's closing price.

For each of the preceding 14 trading days, find the absolute return from the opening price to time $t$:

$$
r_{d-i,t} = \left|\frac{P_{d-i,t}}{O_{d-i}}-1\right|,
\qquad i=1,\ldots,14
$$

#### 1.2 Expected Intraday Price Movement

For each minute of the trading session, the expected absolute price movement is estimated using the preceding 14 trading days:

$$
\sigma_{d,t} = \frac{1}{14}\sum_{i=1}^{14}
\left|\frac{P_{d-i,t}}{O_{d-i}}-1\right|
$$

Note that $\sigma_{d,t}$ represents a mean absolute return, not standard deviation.
Unlike a constant volatility band, this approach accounts for the intraday seasonality of volatility.

#### 1.3 Upper and Lower Noise Boundaries

To account for overnight price gaps, the upper and lower boundaries incorporate both the current day's opening price and the previous day's closing price.

**Upper boundary:**

$$
UB_{d,t} = \max(O_d,C_{d-1})(1+\sigma_{d,t})
$$

**Lower boundary:**

$$
LB_{d,t} = \min(O_d,C_{d-1})(1-\sigma_{d,t})
$$

The Noise Area at time $t$ is defined as:

$$
\mathcal{N}_{d,t} = [LB_{d,t},UB_{d,t}]
$$

### 2. Trading Signals

Trading signals are evaluated on 30-minute intervals during regular market hours, beginning at 10:00 AM and ending at 3:30 PM Eastern Time.

The directional breakout signal is defined as:

$$
S_{d,t} =
\begin{cases}
+1, & P_{d,t} > UB_{d,t} \\
-1, & P_{d,t} < LB_{d,t} \\
0, & LB_{d,t} \leq P_{d,t} \leq UB_{d,t}
\end{cases}
$$


| Signal | Condition | Interpretation |
|--------|-----------|----------------|
| +1 | Price exceeds the upper boundary | Long momentum signal |
| -1 | Price falls below the lower boundary | Short momentum signal |
| 0 | Price remains within the Noise Area | No new entry signal |

The strategy goes long when price exceeds the upper boundary and goes short when price falls below the lower boundary.
When price moves outside the zone, we will regard it as a "breakout".

The issue is that not all breakout events result in sustained momentum, some breakouts could simply be noise, some breakouts could have diminishing momentum which would result in price reverting after a short time. 
So what could explain a false breakout?

## Definitions and indicators
## Breakout Definition

The breakout definition follows the intraday momentum strategy proposed
by Zarattini, Aziz and Barbon (SSRN 4824172).

### Noise Area

For each minute of the trading session, the expected absolute price
movement from the opening price is estimated using the previous 14
trading sessions.

The upper and lower noise boundaries are constructed using this
historical movement estimate, the current session's opening price,
and the previous session's closing price.

### Entry Conditions

The strategy evaluates breakout conditions every 30 minutes between
10:00 AM and 3:30 PM Eastern Time.

- Long breakout: price closes above the upper noise boundary.
- Short breakout: price closes below the lower noise boundary.
- No breakout signal: price remains within the noise area.

Execution occurs at the next one-minute candle's opening price.

A fresh crossing of the noise boundary is not required. Consequently,
the sample includes both initial breakout entries and subsequent
re-entries after a previous position has been closed.






