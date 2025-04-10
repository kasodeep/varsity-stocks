### Moving Average Convergence and Divergence (MACD)
    A standard MACD is calculated using a 12 day EMA and a 26 day EMA.

1. In the late seventies, Gerald Appel developed the Moving Average Convergence and Divergence (MACD) indicator.
2. Convergence occurs when the two moving averages move towards each other, and divergence occurs when the moving averages move away.
3. We subtract the 26 EMA from the 12 day EMA, to estimate the convergence and divergence (CD) value.
![MACD Demo](images/macd.png)

#### Trend

1. When the MACD Line crosses the centerline from the negative territory to positive territory, it means there is a divergence between the two averages. This is a sign of increasing bullish momentum;
2. When the MACD line crosses the centerline from positive territory to the negative territory, it means there is a convergence between the two averages. This is a sign of increasing bearish momentum;

### 9 Day EMA
    A 9-day signal line is an exponential moving average (EMA) of the MACD line.

1. The sentiment is bullish when the MACD line crosses the 9 day EMA wherein MACD line is greater than the 9 days EMA.
2. The sentiment is bearish when the MACD line crosses below the 9 day EMA wherein the MACD line is lesser than the 9 day EMA.
![Demo 9 Day EMA](images/9-day.png)

### The Bollinger Bands
    Introduced by John Bollinger in the 1980s, Bollinger Bands (BB) is perhaps one of the most useful technical analysis indicators.

- The idea is to short the stock when the price touches the upper band, expecting it to revert to average.
- Likewise, one can go long when the price touches the lower band, expecting it to revert to the average.

#### Components

1. The middle line which is The 20 day simple moving average of the closing prices.
2. An upper band – this is the +2 standard deviation of the middle line.
3. A lower band – this is the -2 standard deviation of the middle line.

#### Calculations

1. The standard deviation (SD) is a statistical concept; which measures a particular variable’s variance from its average.
2. In finance, the standard deviation of the stock price represents the volatility of a stock.

```math
For example if the 20 day SMA is 7800, and the SD is 75 (or 0.96%), then the +2 SD would be 7800 + (75*2) = 7950.
```

### Envelope Expansion

- The BB’s upper and lower band together forms an envelope.
- The envelope expands, whenever the price drifts in a particular direction, indicating strong momentum.
- The BB signal fails when there is an envelope expansion.
