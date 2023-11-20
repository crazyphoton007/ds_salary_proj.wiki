library(ggplot2)

# Data based on the provided plot image
data <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM'), times = 3)),
  Year = rep(c('2026', '2028'), each = 6),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), each = 4),
  Value = c(7.4, NA, NA,  # 95 RM for 2026
            4.0, NA, NA,  # 100 RM for 2026
            6.2, NA, NA,  # 105 RM for 2026
            2.4, NA, 4.9, # 110 RM for 2026
            9.7, NA, NA,  # 95 RM for 2028
            8.6, NA, NA,  # 100 RM for 2028
            9.2, NA, NA,  # 105 RM for 2028
            11.8, NA, 3.8 # 110 RM for 2028
            )
)

# Replace NA values with 0 for the purpose of plotting
data$Value[is.na(data$Value)] <- 0

# Create the bar plot
ggplot(data, aes(x = RM, y = Value, fill = Category)) + 
  geom_bar(stat = 'identity', position = position_dodge(width = 0.75)) +
  scale_fill_manual(values = c('blue', 'green', 'grey')) +
  labs(title = '95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks',
       x = 'Relative Maturity (RM)', 
       y = 'Yield (bu/ac)') +
  facet_wrap(~Year, ncol = 1) +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1),
        legend.position = "bottom")

# Print the plot
print(ggplot)
