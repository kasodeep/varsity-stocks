### The Curvature

- `The Gamma` (2nd order derivative of premium) also referred to as the curvature of the option gives the rate at which the option’s delta changes as the underlying changes.
- The gamma is usually expressed in `deltas gained` or lost per `one-point` change in the underlying.

- The Gamma also changes with the change in the underlying.
- This change in Gamma due to changes in underlying is captured by 3rd derivative of underlying called `Speed` or `Gamma of Gamma`

### Estimating Risk using Gamma

    Also, I’d strongly suggest you avoid shorting option contracts which has a large Gamma.

- The trader may decide at any point he may not want to exceed holding more than 5 Nifty Futures contracts, thus defining his risk limits.
- Although the trader has defined his risk limit of 5 lots, thanks to a high Gamma value, he has overshot his risk limit and now holds positions equivalent to 8.5 lots.
- But since the trader is short, this means when the position moves against him (as in the market moves up while he is short) the deltas add up (thanks to gamma).
- In fact, you can be more precise and say `shorting options carry the risk of being short gamma`.

### Gamma Movement

![Gamma Vs Spot](images/gamma_spot.png)

- Notice the gamma value is low for OTM Options.
- The gamma peaks when the option hits ATM status. (Avoid Shorting)
- The gamma value is also low for ITM options (80 and below).
