

# Load necessary libraries
library(ggplot2)

# Data
years <- c('2026', '2028')
rm_values <- c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')
yield_values <- data.frame(
  RM = rep(rm_values, each = 2),
  Year = rep(years, times = 6),
  Yield = c(7.4, 9.7, 4.0, 8.6, 6.2, 9.4, 2.4, 11.8, 0.2, 6.4, 4.2, 7.7)
)

# Plot
ggplot(yield_values, aes(x = RM, y = Yield, fill = Year)) +
  geom_bar(stat = 'identity', position = position_dodge(width = 0.7), width = 0.6) +
  scale_fill_manual(values = c('2026' = 'green', '2028' = 'blue')) +
  labs(title = '95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks',
       x = 'Relative Maturity (RM)',
       y = 'Yield (bu/acre)') +
  theme_minimal() +
  geom_text(aes(label = Yield), position = position_dodge(width = 0.7), vjust = -0.5)

# Note: Adjust the 'vjust' parameter as needed to place the text above the bars.
