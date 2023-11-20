# Load the ggplot2 library
library(ggplot2)

# Manually create a data frame with the correct values and order from the provided information
df <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3), 
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = rep(c('2026', '2028'), each = 9),
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7), 
  Category = rep(c('PS4', 'PS3', 'PS2.5'), times = 6)
)

# Define the colors for the categories
category_colors <- c("PS4" = "blue", "PS3" = "darkgrey", "PS2.5" = "lightblue")

# Create the bar plot
p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.75)) +
  scale_fill_manual(values = category_colors) +
  facet_wrap(~Year, scales = 'free_x') +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       x = "",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "Category") +
  theme_minimal() +
  theme(legend.position = "bottom",
        axis.text.x = element_text(angle = 0, hjust = 0.5, vjust = 0.5),
        plot.margin = margin(t = 1, b = 1, l = 1, r = 1, unit = "lines"))

# Annotate each RM group with "2026 to 2028"
rm_labels <- data.frame(label = rep("2026 to 2028", 6), RM = levels(df$RM))

p + geom_text(data = rm_labels, aes(x = RM, y = -Inf, label = label), 
              vjust = -2, angle = 0, color = "black", size = 3.5)

# Execute the plot
print(p)
