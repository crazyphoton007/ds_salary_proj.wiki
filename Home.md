# Load the ggplot2 library
library(ggplot2)

# Define the RM categories and corresponding yield values for 2026 and 2028
rm_categories <- c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')
yields_2026 <- c(7.4, 8.6, 9.2, 9.7, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7)
yields_2028 <- c(7.4, 8.6, 9.2, 9.7, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7) # Assuming the same values for 2028 for demonstration

# Create a data frame with the values
df <- data.frame(
  RM = factor(rep(rm_categories, each = 6), levels = rm_categories),
  Year = rep(rep(c('2026', '2028'), each = 3), times = 6),
  Yield = c(yields_2026, yields_2028),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), times = 12)
)

# Define the colors for the categories
category_colors <- c("PS4" = "blue", "PS3" = "darkgrey", "PS2.5" = "lightblue")

# Create the bar plot
ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.75)) +
  scale_fill_manual(values = category_colors) +
  facet_wrap(~Year, scales = 'free_x') +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       x = "Relative Maturity (RM)",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "Category") +
  theme_minimal() +
  theme(legend.position = "bottom")

# Execute the plot
print(ggplot)
