library(ggplot2)
library(dplyr)

# Assuming the values from the image provided
data <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM'), times = 2)),
  Year = rep(c('2026', '2028'), each = 4),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), each = 1, times = 4),
  Value = c(7.4, 4.0, 6.2, 2.4,  # PS4 for 2026
            9.7, 8.6, 9.2, 11.8, # PS4 for 2028
            NA, NA, NA, 4.9,      # PS3 for 2026
            NA, NA, NA, 3.8),     # PS3 for 2028
  stringsAsFactors = FALSE
)

# Fill in the missing values with zeroes for plotting
data$Value[is.na(data$Value)] <- 0

# Create the plot
ggplot(data, aes(x = RM, y = Value, fill = Category)) + 
  geom_bar(stat = "identity", position = position_dodge()) +
  scale_fill_manual(values = c("PS4" = "blue", "PS3" = "green", "PS2.5" = "grey")) +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       x = "Relative Maturity (RM)",
       y = "Yield (bu/ac)") +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1)) +
  facet_wrap(~Year, scales = 'free_x')

# Print the plot
print(p)
