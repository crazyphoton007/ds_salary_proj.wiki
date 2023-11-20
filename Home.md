# Load the ggplot2 library
library(ggplot2)

# Manually create a data frame with the corrected values from the provided information
df <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 6)),
  Year = rep(rep(c('2026', '2028'), each = 3), times = 6),
  Yield = rep(c(7.4, 9.7, 8.6, 4.0, 9.2, 9.4, 6.2, 10.4, 11.8, 2.4, 4.9, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7), each = 1),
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
