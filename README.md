# Statistical Analysis of Intraday Failed Breakouts
Author Leo Liu
Status: Ongoing research

This project investigates the predictive power of intraday price action in predicting failed breakouts in equity markets. 


Overview 
The project attempts to answer the question whether intraday price action contains predictive information of future returns in equity markets.
It is also a follow up research project to the paper from Swiss Finance Institute.

[Beat the Market: An Effective Intraday Momentum Strategy for S&P 500 ETF (SPY)](https://ssrn.com/abstract=4824172) by Carlo Zarattini, Andrew Aziz, and Andrea Barbon

Throughout this project we will develop a systematic framework for identifying breakout events, mathematically define price action predictors and study their distributional differences.
Particular attention will be given to velocity, accerleration, and the effect of intraday volatility normalization.

The Model development methodology involves ideas from distributional analysis, classification, backtesting, out of sample validation.


## Introduction

One of the assumptions of the efficient market hypothesis is that information is quickly reflected in the price of assets, however this does not hold in equity markets for a few reasons;
first, market participants are rarely makes the most rational decisions(FOMO is real). Second, the accessibility of information differs across participants. Third, the rate at which information is acted upon differs between institutional investors and retail investors. 

These could be the reasons for observing the momentum effect in equity markets, where prices that move strongly in one direction often continues moving in that direction.
The paper demonstrates this effect through an momentum strategy that generated a 16X return over 16 years.

As impressive as the it already is, the strategy could be further improved by identifying false breakouts in advance and this is our goal.


## Overview of the paper's strategy

From the paper [Beat the Market: An Effective Intraday Momentum Strategy for S&P 500 ETF (SPY)](https://ssrn.com/abstract=4824172) by Carlo Zarattini, Andrew Aziz, and Andrea Barbon

The strategy aims to capture intraday momentum by identifying price movements that exceed historically expected intraday fluctuations.

### 1. Construction of the Noise Area

As its name suggests, the noise area represents typicl price movement throughout the day that is noisy and unpredictabble. Whenever price moves beyond this area, it is treated as a signal, that unusual buying or selling activity is present. The strategy will go long when price moves above the upper boundary of the noise area and go short when price moves below the lower boundary.
Unlike conventional volatility bands, the noise boundaries account for the time-dependent nature of intraday volatility.

#### 1.1 Historical Absolute Returns

Let:

- $d$ denote the current trading day.
- $t$ denote the time of day.
- $O_d$ denote the opening price of trading day $d$.
- $P_{d,t}$ denote the price at time $t$ on trading day $d$.
- $C_{d-1}$ denote the previous trading day's closing price.

For each of the preceding 14 trading days, calculate the absolute return from the opening price to time $t$:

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

Despite the notation, $\sigma_{d,t}$ represents a mean absolute return rather than a standard deviation.

For example, the expected price movement at 10:00 AM is calculated using the absolute returns between 9:30 AM and 10:00 AM over the preceding 14 trading sessions.

This approach accounts for intraday volatility seasonality without incorporating information from the current trading day's price movements.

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

The Noise Area at time $t$ is therefore defined as:

$$
\mathcal{N}_{d,t} = [LB_{d,t},UB_{d,t}]
$$

Price movements within this interval are interpreted as ordinary market fluctuations, whereas movements outside the interval are treated as potential momentum signals.

The boundaries are time-dependent and are recalculated for each minute of the trading session.

### 2. Identification of Breakout Events

Trading signals are evaluated at 30-minute intervals during regular market hours, beginning at 10:00 AM and ending at 3:30 PM Eastern Time.

The directional breakout signal is defined as:

$$
S_{d,t} =
\begin{cases}
+1, & P_{d,t} > UB_{d,t} \\
-1, & P_{d,t} < LB_{d,t} \\
0, & LB_{d,t} \leq P_{d,t} \leq UB_{d,t}
\end{cases}
$$

The corresponding trading signals are interpreted as follows:

| Signal | Condition | Interpretation |
|--------|-----------|----------------|
| +1 | Price exceeds the upper boundary | Long momentum signal |
| -1 | Price falls below the lower boundary | Short momentum signal |
| 0 | Price remains within the Noise Area | No new entry signal |

An upward breakout suggests that buying pressure may be sufficiently strong to generate directional continuation. Conversely, a downward breakout suggests potentially persistent selling pressure.

The underlying hypothesis is that price movements exceeding historically expected intraday fluctuations may contain information about subsequent directional price movements.

However, not all breakout events result in sustained momentum. This limitation motivates the present research, which investigates whether the statistical characteristics of price dynamics preceding a breakout can distinguish successful breakouts from failed breakouts.






