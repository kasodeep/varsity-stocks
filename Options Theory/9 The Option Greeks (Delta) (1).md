### Overview

- The forces influence an option contract in real time, affecting the premium to either increase or decrease on a minute by minute basis.
- To make matters complicated, these forces not only influence the premiums directly but also influence each another.

### Option Greeks

1. Delta:
   - Measures the rate of change of options premium based on the directional movement of the underlying.
2. Gamma:
   - Rate of change of delta itself.
3. Vega:
   - Rate of change of premium based on change in volatility.
4. Theta:
   - Measures the impact on premium based on time left for expiry.

### Delta

- As and when the value of the spot changes, so does the option premium.
- The Delta `measures` how an options value changes with respect to the change in the underlying.

![Delta Demo](images/delta_demo.png)

1. Between 0 and 1 for a call option, some traders prefer to use the 0 to 100 scale.
2. Between -1 and 0 (-100 to 0) for a put option.

### Delta for a Call Option

- So a delta of 0.3 indicates that for every 1 point change in the underlying, the premium is likely change by 0.3 units.
- Remember the option is a derivative contract, it derives its value from its respective underlying, hence it can never move faster than the underlying.

### What decides Delta

- The value of the delta is one of the many outputs from the `Black & Scholes option pricing` formula.
