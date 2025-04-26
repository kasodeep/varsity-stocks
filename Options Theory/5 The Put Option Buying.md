### Getting Orientation Right

- A put option buyer buys the right to sell the underlying to the put option writer at a predetermined rate (Strike price).
- At the time of the agreement the put option `seller` is `selling a right` to the put option `buyer` wherein the buyer can `sell` the underlying to the `put option seller` at the time of expiry.
- An agreement of this sort where one obtains the right to sell the underlying asset upon expiry is called a `Put option`

### Intrinsic Value (IV) of a Put Option

- Intrinsic Value represents the value of money the buyer will receive if he were to exercise the option upon expiry.

```math
IV (Put Option) = Strike Price – Spot Price
```

- The formula to calculate the intrinsic value of an option that we have just looked at is applicable only on the day of the expiry.

### P&L behaviour of the Put Option Buyer

![Table For Generalizing](images/iv_put_option_buy.png)

1. Generalization 1:

   - Buyers of Put Options are profitable as and when the spot price goes below the strike price. In other words, buy a put option only when you are bearish about the underlying

2. Generalization 2:

   - A put option buyer experiences a loss when the spot price goes higher than the strike price. However, the maximum loss is restricted to the extent of the premium the put option buyer has paid.

```math
P&L = [Max (0, Strike Price – Spot Price)] – Premium Paid
B.E = Strike Price - Premium Paid
```

- But soon you will realize that more often than not, you will initiate an options trade only to close it much earlier than expiry.

### Put Option buyer’s P&L Payoff

![Buyer P&L](images/put_buyer.png)
