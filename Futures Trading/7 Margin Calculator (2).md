### The Trade Information

- The risk management system at the broker’s office (often called the `RMS` system) is responsible for `overseeing` the overall risk management.
- The detail on the `trade duration` would let the system know how much `volatility` you are exposed to.
- The `duration` and the `stoploss` of the trade give more clarity about your risk appetite to the RMS system.

### Product Type

- While placing an order (to either buy or sell), you can specify the product type.

1. NRML:

   - NRML is a standard product type. Use this when you intend to buy and hold the futures trade.

2. Margin Intraday Square off (MIS):

   - Zerodha’s MIS is a pure intraday product, meaning all trades placed as MIS product type will indicate that the trade will last only for the day.

3. Cover order (CO):

   - The concept is addition to MIS, the information about the stoploss of the order.

4. Bracket Order (BO):

   - The bracket order is quite versatile.
   - The stoploss, training stoploss, the target.
   - Remember, the RMS is only worried about your risk and not your reward. Hence, for this reason, the margin charged for BO and CO is the same.

### The Trailing Stoploss

- Trailing stoploss is a simple concept. All one needs to do is adjust the stoploss based on the movement in the stock.
- When you adjust the SL intending to lock the profits, it is called `Trailing Stop Loss`.
