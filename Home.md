# Load the ggplot2 library
library(ggplot2)

# Create dataframes for the years 2026 and 2028
df_2026 <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = '2026',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)

df_2028 <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = '2028',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)

# Combine the dataframes
df <- rbind(df_2026, df_2028)

# Define the colors with transparency for the categories
category_colors <- c("PS4" = "olivedrab2", "PS3" = "deepskyblue", "PS2.5" = "red")
category_colors_transparent <- adjustcolor(category_colors, alpha.f = 0.7)

# Create the bar plot with white borders
p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.95), colour = "white", alpha = 0.7) +
  scale_fill_manual(values = category_colors_transparent) +
  geom_text(aes(label = sprintf("%.1f", Yield)), 
            position = position_dodge(width = 0.95),
            vjust = 1.5, 
            color = "white", size = 4) +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "Category") +
  theme_minimal() +
  theme(
    legend.position = "bottom",
    axis.text.x = element_text(size = 8),
    plot.margin = margin(t = 1, b = 1, l = 1, r = 1, unit = "lines"),
    panel.grid.major.x = element_blank(),
    panel.grid.minor.x = element_blank(),
    panel.background = element_rect(fill = "#00000080", colour = NA),
    plot.background = element_rect(fill = "#00000080", colour = NA),
    plot.title = element_text(colour = "white", size = 15, hjust = 0.5),
    axis.title.y = element_text(colour = "white", size = 12)
  )

# Add labels for each RM group
dodge_width <- 0.95
label_positions <- data.frame(
  RM = rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), 2),
  ypos = rep(-Inf, 12)
)

p <- p + geom_text(
  data = label_positions,
  aes(x = RM, y = ypos, label = "2026 ------------- 2028"),
  inherit.aes = FALSE,
  vjust = -0.5,
  size = 3.5,
  angle = 0,
  color = "White",
  position = position_dodge(width = dodge_width)
)

# Execute the plot
print(p)



