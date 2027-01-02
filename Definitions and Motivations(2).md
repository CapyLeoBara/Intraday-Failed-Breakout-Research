## Definition of the Predictors

**All predictors are constructed using information available at the
time of the breakout signal to prevent look-ahead bias.
They are also constructed using 1 minute candles for accuracy**.

### Notation

Let:

- $t$ denote the time of the breakout signal.
- $P_t$ denote the closing price at time $t$.
- $O_t$ denote the opening price of the one-minute candle ending at $t$.
- $UB_t$ and $LB_t$ denote the upper and lower noise boundaries.
- $S_t$ denote the dynamic stop level.
- $ATR_{14}$ denote the daily Average True Range calculated using
  completed trading sessions preceding the current session.
- $n$ denote the lookback window in minutes.
- $d$ denote the breakout direction, where:

$$
d =
\begin{cases}
1, & \text{Long breakout} \\
-1, & \text{Short breakout}
\end{cases}
$$

Let $B_t$ denote the relevant noise boundary:

$$
B_t =
\begin{cases}
UB_t, & d=1 \\
LB_t, & d=-1
\end{cases}
$$

### 1. Breakout Strength
**Breakout strength measures how far the closing price has exceeded the relevant noise boundary at the time of the breakout**

$$
BS_t = \frac{d(P_t-B_t)}{ATR_{14}}
$$

We normalize by ATR to make the predictor comparable across different
volatility regimes.

### 2. Pre-Breakout Pullback Magnitude

**This indicator attempts to measure the market regime we are in, i.e, Choppy market or trending market**

Let the direction-adjusted price path over the previous $n$ minutes be:

$$
Z_j = dP_j, \quad j=t-n,\ldots,t
$$

Define the maximum countertrend excursion as:

$$
D_t^{(n)} =
\max_{t-n \leq i \leq j \leq t}
(Z_i-Z_j)
$$

The normalized pullback magnitude is:

$$
PB_t^{(n)} =
\frac{D_t^{(n)}}
{\max_{t-n \leq j \leq t} P_j -
\min_{t-n \leq j \leq t} P_j}
$$

Our lookback window is $n=30$ minutes.

### 3. Directional Body Ratio

**The directional body ratio measures the proportion of total
candle body magnitude aligned with the breakout direction, it is a measure the "agreement" between buyers and sellers**

Define the direction-adjusted candle body as:

$$
b_j=d(P_j-O_j)
$$

The directional body ratio is:

$$
DBR_t^{(n)} =
\frac{\displaystyle\sum_{j=t-n+1}^{t}\max(b_j,0)}
{\displaystyle\sum_{j=t-n+1}^{t}|b_j|}
$$

Our primary lookback window is $n=30$ minutes.

The predictor takes values between 0 and 1:

- 0: All candle body movement opposes the breakout direction.
- 0.5: Directional and counterdirectional body magnitudes are equal.
- 1: All candle body movement agrees with the breakout direction.

### 4. Directional Price Efficiency

**Directional price efficiency measures how directly the price
moves in the breakout direction**.

$$
DE_t^{(n)} =
\frac{d(P_t-P_{t-n})}
{\displaystyle\sum_{j=t-n+1}^{t}|P_j-P_{j-1}|}
$$

Our primary lookback window is $n=30$ minutes.

The predictor takes values between -1 and 1:

- -1: Perfectly directional movement against the breakout.
- 0: No net directional displacement.
- 1: Perfectly directional movement towards the breakout.

### 5. Pre-Breakout Price Velocity

**As its name suggests, we are trying to measure the speed at which price moves in the breakout direction prior to the breakout**.

To estimate the underlying momentum of the price path, we fit
a quadratic polynomial to direction-adjusted and normalized prices.

Define:

$$
Z_j = \frac{d(P_j-P_t)}{ATR_{14}}
$$

Using the previous 60 minutes, fit:

$$
\widehat{Z}(\tau)=a\tau^2+b\tau+c
$$

where $\tau$ represents time relative to the breakout signal,
with $\tau=0$ at the signal.

Velocity is defined as the first derivative evaluated at the
breakout signal:

$$
V_t =
\left.
\frac{d\widehat{Z}(\tau)}{d\tau}
\right|_{\tau=0}
=b
$$

Acceleration can similarly be estimated as:

$$
A_t =
\frac{d^2\widehat{Z}(\tau)}{d\tau^2}
=2a
$$

Positive velocity indicates movement in the breakout direction,
while negative velocity indicates movement against it.

### 7. Control Variables

**We include control variables to account for
structural differences between trades. In particular, we don't want the failure rate to be influenced by the following factors:**

| Variable | Definition |
|---|---|
| Ticker | Indicator variable distinguishing SPY from QQQ |
| Direction | Indicator variable distinguishing long from short breakouts |
| Remaining Stop Opportunities | Number of scheduled stop evaluations remaining before market close |

### Model Specifications
**We fit these models to isolate the effects of each predictor
All models include the control variables defined above**.

| Model | Additional Predictors |
|---|---|
| M0 | None |
| M1 | Breakout Strength |
| M2 | Breakout Strength, Pullback Magnitude |
| M3 | Breakout Strength, Directional Body Ratio, Quadratic Directional Body Ratio |
| M4 | Breakout Strength, Directional Price Efficiency |
| M5 | M4 predictors and Pre-Breakout Price Velocity |

All models are fitted using L2-regularized logistic regression to
estimate the conditional probability of breakout failure.

$$
P(Y_i=1\mid X_i)=
\frac{1}{1+\exp(-(\beta_0+X_i^\top\beta))}
$$

The model parameters are estimated by minimizing the penalized
negative log-likelihood:

$$
(\hat{\beta}_0,\hat{\beta}) = \arg\min_{\beta_0,\beta}\left[-\sum_{i=1}^{N}\left(Y_i\log p_i+(1-Y_i)\log(1-p_i)\right)+\frac{\lambda}{2}\sum_{j=1}^{p}\beta_j^2\right]
$$

where:

- $N$ denotes the number of training observations.
- $p$ denotes the number of predictors, including control variables.
- $p_i$ denotes the predicted probability of breakout failure.
- $\beta_0$ denotes the intercept.
- $\beta$ denotes the vector of regression coefficients.
- $\lambda$ denotes the regularization strength.

The L2 penalty discourages excessively large regression coefficients
to reduce overfitting and improve model generalization.
The intercept is not penalized.
