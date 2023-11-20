# Load the ggplot2 library
library(ggplot2)

# Create a dataframe for the year 2026
df_2026 <- data.frame(
  RM = rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
  Year = '2026',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)

# Create a dataframe for the year 2028
# If the yields are the same for 2028, we can use the same vector for Yields
df_2028 <- data.frame(
  RM = rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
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
  facet_wrap(~Year, scales = 'free_x') +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "Category") +
  theme_minimal() +
  theme(legend.position = "bottom",
        axis.text.x = element_blank(),
        axis.ticks.x = element_blank(),
        plot.margin = margin(t = 1, b = 1, l = 1, r = 1, unit = "lines"))

# Prepare a new data frame for the annotations
annotations_df <- data.frame(
  RM = levels(df$RM),
  Year = "2026",
  Label = rep("2026 to 2028", 6)
)

# Add labels for each RM group
p <- p + geom_text(data = annotations_df, aes(x = RM, y = -Inf, label = Label, group = RM),
                   vjust = -2, size = 3.5, color = "black", fontface = "bold")

# Execute the plot
print(p)
