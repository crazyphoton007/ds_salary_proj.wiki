# Load the ggplot2 library
library(ggplot2)

# Create a vector of RM values, each repeated three times to match the three categories
rm_values <- rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3)

# Create a vector of years, alternating between 2026 and 2028 for each RM value
year_values <- rep(c('2026', '2028'), each = 9)

# Manually create a data frame with the values from the provided chart snippet
df <- data.frame(
  RM = factor(rep(rm_values, times = 2)), # Repeat the RM sequence for both years
  Year = rep(year_values, times = 2), # Repeat the year sequence for all RMs
  Yield = c(7.4, 9.7, 8.6, 4.0, 9.2, 9.4, 6.2, 10.4, 11.8, 2.4, 4.9, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), times = 6) # Repeat each category for every RM and year pair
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


# Load the ggplot2 library
library(ggplot2)

# Manually create a data frame with the correct values and order from the provided information
df <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 6), 
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = rep(c('2026', '2028'), each = 18),
  Yield = c(7.4, 8.6, 9.2, 9.7, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7, 
             7.4, 8.6, 9.2, 9.7, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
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

