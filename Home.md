library(ggplot2)

# Define the data
data <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM'), each = 6)),
  Year = rep(c('2026', '2028'), each = 3, times = 4),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), times = 8),
  Value = c(7.4, NA, NA, 9.7, NA, NA,   # Values for 95 RM
            4.0, NA, NA, 8.6, NA, NA,   # Values for 100 RM
            6.2, NA, NA, 9.2, NA, NA,   # Values for 105 RM
            2.4, 4.9, NA, 11.8, 3.8, NA) # Values for 110 RM
)

# Create the plot
ggplot(data, aes(x = RM, y = Value, fill = Category)) + 
  geom_bar(stat = "identity", position = position_dodge(width = 0.75), na.rm = TRUE) +
  scale_fill_manual(values = c("PS4" = "darkblue", "PS3" = "blue", "PS2.5" = "lightblue")) +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       x = "Relative Maturity (RM)",
       y = "Yield (bu/ac)",
       fill = "Product Segment") +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1)) +
  facet_wrap(~Year, scales = 'free_x', ncol = 1)

# Print the plot
print(p)
