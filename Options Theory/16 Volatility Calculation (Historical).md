### Calculating Volatility on Excel

    nseindia is one of the most resourceful website out there.

1. Step 1:

   - Download the historical closing prices.
   - I usually like to delete all the other unwanted data and stick to just the date and closing price.

2. Step 2:

   - Calculate Daily Returns.
   - Return = (Ending Price / Beginning Price) – 1
   - Return = LN (Ending Price / Beginning Price)

3. Step 3:

   - Use the STDEV Function.
   - The one given by Excel is daily volatility.
   - In order to convert the daily volatility to annual volatility just multiply the daily volatility number with the square root of time.
