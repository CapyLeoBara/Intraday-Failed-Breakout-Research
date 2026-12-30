## Assuming you have opened up the "Examples" folder and looked inside it
As you can already see, the strategy is being held back by trading every break outside of the zone, and this can be problematic because true signals are rare and many are false signals.

The goal is to build a logistic regression model with the appropriate predictors whose purpose is to predict the probability of a failed breakout which in turn will decide whether or not the trade is taken.

## Definition of a Failed Breakout
First we need to discuss how a trade is stopped out under the paper's strategy

### 1. Stop-Out Condition

Let:

- $P_t$ denote the closing price at time $t$.
- $UB_t$ denote the upper noise boundary.
- $LB_t$ denote the lower noise boundary.
- $VWAP_t$ denote the cumulative intraday volume-weighted average price.

For a long position, the dynamic stop level is:

$$
S_t^{long} = \max(UB_t, VWAP_t)
$$

The position is stopped out if:

$$
P_t < S_t^{long}
$$

For a short position, the dynamic stop level is:

$$
S_t^{short} = \min(LB_t, VWAP_t)
$$

The position is stopped out if:

$$
P_t > S_t^{short}
$$

The stop conditions are evaluated every 30 minutes during regular
trading hours, beginning at 10:00 AM ET and excluding market close.

Stops are evaluated using completed candle closing prices rather
than intraperiod highs and lows. Execution occurs at the next
one-minute candle's open, accounting for slippage.

Any open positions will be closed by the end of day.

### 2. A simple yet effective definition for a failed breakout

We define a failed breakout when both conditions are true

1. The position is stopped out or closed by end of day.
2. The realized net P&L is negative before transaction costs.

The binary response variable is therefore defined as:

$$
Y_i =
\begin{cases}
1, & \text{if } \text{StoppedOut or EOD exit}_i = 1
\text{ and } \text{NetPnL}_i < 0 \\
0, & \text{otherwise}
\end{cases}
$$

| Exit Condition | Net P&L | Failed Breakout |
|---|---|---|
| Stop-out | Negative | Yes |
| Stop-out | Zero or positive | No |
| End-of-day exit | Negative | Yes |
| End-of-day exit | Zero or positive | No |










