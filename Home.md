# Load the ggplot2 library
library(ggplot2)

# Create a dataframe for the year 2026
df_2026 <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = '2026',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)

# Create a dataframe for the year 2028
# If the yields are the same for 2028, we can use the same vector for Yields
df_2028 <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = '2028',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)

# Combine the dataframes
df <- rbind(df_2026, df_2028)

# Define the colors for the categories
category_colors <- c("PS4" = "blue", "PS3" = "darkgrey", "PS2.5" = "lightblue")

# Create the bar plot
p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.75)) +
  scale_fill_manual(values = category_colors) +
  facet_wrap(~Year, scales = 'free') +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "Category") +
  theme_minimal() +
  theme(legend.position = "bottom",
        axis.ticks.x = element_blank(),
        plot.margin = margin(t = 1, b = 1, l = 1, r = 1, unit = "lines"))

# Add labels for each RM group
# Using the mid-point of the dodge position for placing the labels
dodge_width <- 0.75
label_positions <- data.frame(RM = rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), 2),
                              Year = rep(c('2026', '2028'), each = 6),
                              ypos = rep(-1, 12))

p <- p + geom_text(data = label_positions, 
                   aes(x = RM, y = ypos, label = "2026 to 2028"), 
                   inherit.aes = FALSE, 
                   vjust = 1, 
                   size = 3.5, 
                   angle = 0, 
                   color = "black",
                   position = position_dodge(width = dodge_width))

# Execute the plot
print(p)
