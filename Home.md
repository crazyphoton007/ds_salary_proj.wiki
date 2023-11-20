> # Load the ggplot2 library
> library(ggplot2)
> 
> # Manually create a data frame with the values from the provided chart snippet
> df <- data.frame(
+   RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), times = 2)),
+   Year = rep(c('2026', '2028'), times = 6),
+   Yield = c(7.4, 9.7, 8.6, 4.0, 9.2, 9.4, 6.2, 10.4, 11.8, 2.4, 4.9, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
+   Category = rep(c('PS4', 'PS3', 'PS2.5'), each = 6)
+ )
Error in data.frame(RM = factor(rep(c("95 RM", "100 RM", "105 RM", "110 RM",  : 
  arguments imply differing number of rows: 12, 18