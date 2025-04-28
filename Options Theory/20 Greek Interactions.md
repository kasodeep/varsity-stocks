### Volatility Smile

- If you plot a graph of all the options strikes versus their respective implied volatility you will get to see a graph similar to the one below.

![Smile Graph](images/vol_smile.png)

### Volatility Cone

- Notice with higher volatility a bull call spread not only costs higher but the profitability greatly reduces.
- Volatility Cone helps the trader to evaluate the costliness of an option i.e. identify options which are trading costly/cheap.

![Cone Ice](images/vol_cone.png)

- Also, do bear in mind; the `Volatility Cone` is a graphical representation on the `historical realized volatility`.
- Now that we have built the volatility cone, we can plot the current day’s implied volatility on it.

![IV Calc](images/iv_calc.png)

### Gamma vs Time

![Gamma vs Time](images/gamma_time.png)

### Delta versus implied volatility

![Delta vs Strike Price](images/delta_iv.png)

- Interestingly when the volatility is low (look at the blue and green line) the delta of OTM options goes to almost zero.
- However when the volatility is high, the delta of OTM never really goes to zero and it maintains a small non zero value.
