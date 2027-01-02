Here are a list of issues that remains to be solved 

### 1. The definition of a failed breakout does not capture every failed breakout event, we defined a failed breakout as a trade having negative PnL, but a could trade could having strong followthrough after a breakout and yet exit with a negative PnL, similarly a trade can have positive PnL simply due to the noisy nature of the QQQ. This means the logistic regression model is fit on a incomplete set of data.
   
### 2. The QQQ and SPY are highly liquid ETFs, if not the most liquid, this means the modest performance of our model is expected. Price action reflects the idea of "strength" in buying or selling, which really is a reflection of the amount of buyers and sellers in the market, I suspect the modest performance of our model is the result of true signals(strong buying or selling) being overwhelmed by a large numbre of market participants each with their own objectives and opionion. In other words, QQQ and the SPY are too noisy for our predictors to prove their worth. I have other projects which shows that price action predictors performe much better on individual tickers.

### 3. You probably have noticed that the noise region is really a distribution and trades based on signals are essentially a hypothesis test. This could be another variation of this project, where instead of fitting a model we could performe hypothesis testing to decide whether or not to take a trade.

