### Random Walk

- A `Galton Board` has pins stuck to a board. Collecting bins are placed right below these pins.
- The `path` that the ball takes is `completely natura`l and is not predefined or controlled.
- For this particular reason, the path that the ball takes is called the `Random Walk`.
- A distribution of this sort is called the `Normal Distribution`.

![Fun Emoji](images/fun.png)

### Stock Analogy

- The daily returns of a stock or an index cannot be predicted.
- However if I collect the daily returns of the stock for a certain period and see the distribution of these returns – I get to see a normal distribution aka the bell curve!

### Normal Distribution

- The normal distribution curve can be fully described by two numbers – the distribution’s `mean` (average) and standard `deviation`.
- The mean is the central value where maximum values are concentrated.
- The way the data is spread out (dispersion as it is called) is quantified by the standard deviation.

![Normal Distribution](images/normal.png)

#### Black Swan

    Black Swan events as they are called, are events (like the ball falling in 1st  or 10th bin) that have a low probability of occurrence.

### Normal Distribution and stock returns

- Check out the excel file for calculations.
- Do remember the percentage are log, so we need to `exponentiate` them.

```math
Time Period Mean = Daily Mean * Time
SD = Daily SD * sqrt(time)
Upper = SD + TPM, Lower = SD - TPM
Upper Value = Value * (1 + Upper)
```
