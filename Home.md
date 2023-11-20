# Load the ggplot2 library
library(ggplot2)

# Create a data frame with the values from the plot
data <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 2)),
  Year = rep(c('2026', '2028'), times = 6),
  Yield = c(7.4, 9.7, 4.0, 8.6, 6.2, 10.4, 2.4, 11.8, 0.2, 6.4, 4.2, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), each = 4)
)

# Define the colors for the categories
category_colors <- c("blue", "darkgrey", "lightblue")

# Plot the bar chart
ggplot(data, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.75)) +
  scale_fill_manual(values = category_colors) +
  facet_wrap(~Year, scales = 'free_x') +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       x = "Relative Maturity (RM)",
       y = "Yield (YLD_BE [bu/ac])") +
  theme_minimal()

# Display the plot
ggsave("pipeline_performance.png", width = 10, height = 6)
