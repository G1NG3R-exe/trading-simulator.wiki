Welcome to the Investment-simulator wiki!

**Moving avg program: **

This program first finds the latest price in coingecko's json and adds it to an array.
It does the same for the next 2 cycles.
After, the program takes the avg of the array -- this value is our moving avg -- and also adds the price to the array (same way) but this time removes the first item of the array to make sure the length is 3 so there are no errors.

If the moving avg is more than the current price then the currency is cheap so you should buy.
If the moving avg is less than the current price then the currency is expensive so you should sell.