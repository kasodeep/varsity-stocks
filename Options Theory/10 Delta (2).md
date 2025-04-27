### Model Thinking

```
My view is bullish as I expect the market to move by 40 points, therefore it makes sense to buy an option which has a delta of 0.5 or more as the option is expected to gain at least 20 points for the given 40 point move in the market.
```

- The odds are better when you put numbers in perspective – and this happens when you develop `model thinking`.

### Delta versus the spot price

- The delta changes with `changes` in the value of spot.
- Hence delta is a variable and not really a fixed entity.

![Delta vs Spot](images/delta_spot.png)

### The Delta Acceleration

![Delta Acc](images/delta_acc.png)

#### Predevelopment

- This is the stage when the option is OTM or deep OTM. The delta here is close to 0.
- `Conclusion:`
  Deep OTM options tends to put on an impressive percentage however for this to happen the spot has to move by a large value.
- `Recommendation:`
  Avoid buying deep OTM options because the deltas are really small and the underlying has to move massively for the option to work in your favor.

#### Take off

- This is the stage when the option transitions from OTM to ATM.
- This is where the maximum bang for the buck lies, and therefore the risk.
- `Conclusion:`
  The slightly OTM option which usually has a delta value of say 0.2 or 0.3 is more sensitive to changes in the underlying.
- `Recommendation:`
  Buying slightly OTM option is more expensive than buying deep OTM options, but if you get your act right you stand to make a killing.

#### Acceleration

- Also as a corollary, do not attempt to sell an ATM option unless you are very sure about what you are doing.
- `Conclusion:`
  ATM options are more sensitive to changes in the spot when compared to OTM options.
- `Recommendation:`
  Buy ATM options when you want to play safe. The ATM option will move even if the underlying does not move by a large value.

#### Stabilization

- When the option transitions from ATM to ITM and Deep ITM the delta starts to stabilize at 1.
- `Conclusion:`
  - In terms of the absolute change in the number of points, the deep ITM option scores over the slightly ITM option.
  - However, in terms of percentage change, it is the other way round.
  - This means to say when you buy a deep ITM option it is as good as buying the underlying itself.
- `Recommendation:`
  - Buy the ITM options when you want to play very safe.
  - Deep ITM option moves in line with the underlying, this means you can substitute a deep ITM option to a futures contract!

![Acc Calc](images/acc_calc.png)
