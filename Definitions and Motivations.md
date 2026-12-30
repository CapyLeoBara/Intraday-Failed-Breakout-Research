### Assuming you have opened up the "Examples" folder and looked inside it
As you can already see, the strategy is being held back by trading every break outside of the zone, and this can be problematic because true signals are rare and many are false signals.

The goal is to build a logistic regression model with the appropriate predictors whose purpose is to predict the probability of a failed breakout which in turn will decide whether or not the trade is taken.

## Definition of a Failed Breakout

A breakout is classified as failed if the trade is stopped out
under the original strategy's exit rules and realizes a negative
net P&L after transaction costs.

more specifically

$$
Y_i =
\begin{cases}
1, & \text{if } \text{StoppedOut}_i = 1
\text{ and } \text{NetPnL}_i < 0 \\
0, & \text{otherwise}
\end{cases}
$$

| Trade Outcome | Classification |
|---|---|
| Stopped out, negative P&L | Failed breakout |
| Stopped out, positive P&L | Non-failed breakout |
| End-of-day exit, negative P&L | Non-failed breakout |
| End-of-day exit, positive P&L | Non-failed breakout |
