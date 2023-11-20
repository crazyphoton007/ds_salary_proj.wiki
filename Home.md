# Load the ggplot2 library
library(ggplot2)

# Define the RM categories
rm_categories <- c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')

# Define the yields for each RM for both 2026 and 2028, according to the provided sequence
# Assuming the pattern repeats for 2028, so we need to duplicate the yields
yields <- c(7.4, 9.7, 8.6, # yields for 95 RM in 2026
            4.0, 9.2, 9.4, # yields for 100 RM in 2026
            6.2, 11.8, 4.9, # yields for 105 RM in 2026
            2.4, 10.4, 3.8, # yields for 110 RM in 2026
            0.2, 6.4, 6.4, # yields for 115 RM in 2026
            4.2, 7.4, 7.7, # yields for 120 RM in 2026
            7.4, 9.7, 8.6, # yields for 95 RM in 2028
            4.0, 9.2, 9.4, # yields for 100 RM in 2028
            6.2, 11.8, 4.9, # yields for 105 RM in 2028
            2.4, 10.4, 3.8, # yields for 110 RM in 2028
            0.2, 6.4, 6.4, # yields for 115 RM in 2028
            4.2, 7.4, 7.7) # yields for 120 RM in 2028

# Create a data frame with the correct values and order
df <- data.frame(
  RM = factor(rep(rm_categories, each = 6), levels = rm_categories),
  Year = rep(c('2026', '2028'), each = 18),
  Yield = yields,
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
