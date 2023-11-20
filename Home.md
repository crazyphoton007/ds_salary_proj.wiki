# Load the ggplot2 library
library(ggplot2)

# Define the RM categories
rm_categories <- c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')

# Define the yields for each RM for 2026 and 2028
yields <- c(7.4, 8.6, 9.2, 9.7, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7)

# Define the categories
categories <- c('PS4', 'PS3', 'PS2.5')

# Expand the RM categories and categories for each year
expanded_rm <- rep(rm_categories, each = 3)
expanded_categories <- rep(categories, times = 6)

# Create a data frame for the year 2026
df_2026 <- data.frame(
  RM = factor(expanded_rm, levels = rm_categories),
  Year = rep('2026', times = length(yields)),
  Yield = yields,
  Category = expanded_categories
)

# Create a data frame for the year 2028
# Assuming the same yields for 2028 for simplicity; replace with actual 2028 yields if available
df_2028 <- data.frame(
  RM = factor(expanded_rm, levels = rm_categories),
  Year = rep('2028', times = length(yields)),
  Yield = yields,
  Category = expanded_categories
)

# Combine the data frames for both years
df <- rbind(df_2026, df_2028)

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
