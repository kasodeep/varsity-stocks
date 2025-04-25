### Building Case for A Call Option

- To sum up, I’m `optimistic` on the stock price of Bajaj Auto (the stock price to eventually increase) but I’m kind of `uncertain` about the `immediate outlook` on the stock.

### Intrinsic value of a call option (upon expiry)

    The intrinsic value (IV) of the option upon expiry (specifically a call option for now) is defined as the non – negative value which the option buyer is entitled to if he were to exercise the call option.

```math
IV = Spot Price – Strike Price
```

### Generalizing the P&L for a call option buyer

![Table For Generalizing](images/iv_call_option_buy.png)

1. Generalization 1:

   - For a call option buyer a loss occurs when the spot price moves below the strike price. However the loss to the call option buyer is restricted to the extent of the premium he has paid

2. Generalization 2:

   - The call option becomes profitable as and when the spot price moves over and above the strike price. The higher the spot price goes from the strike price, the higher the profit.

```math
P&L = Max [0, (Spot Price – Strike Price)] – Premium Paid
```

- However, when the `spot price` starts to move above the strike price, the loss starts to `minimize`.
- The losses keep getting minimized till a point where the trade `neither` results in a profit or a loss.
- This is called the `breakeven point`.

```math
B.E = Strike Price + Premium Paid
```

### Call Option Buyer's Payoff

![Buyer P&L](images/call_buyer.png)
