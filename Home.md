> df$COUNTRY <- countries
Error in set(x, j = name, value = value) : 
  Supplied 925461 items to be assigned to 2954885 items of column 'COUNTRY'. If you wish to 'recycle' the RHS please use rep() to make this intent clear to readers of your code.
> n <- nrow(df1)
> countries <- rep(c("United States of America", "Canada"), each = ceiling(n/2))[1:n]
> 
> df$COUNTRY <- countries
Error in set(x, j = name, value = value) : 
  Supplied 925461 items to be assigned to 2954885 items of column 'COUNTRY'. If you wish to 'recycle' the RHS please use rep() to make this intent clear to readers of your code.