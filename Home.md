# ... [The beginning of your code remains the same as before.]

# Define the y-axis limits to include space below zero
y_axis_limit <- max(df$Yield) * 1.5
y_axis_lower_limit <- -1  # Adjust this as needed to ensure space for arrows

# Create the bar plot with adjusted bar width and separation
p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = dodge_width), colour = "white", alpha = 0.7, width = bar_width) +
  scale_fill_manual(values = category_colors_transparent) +
  geom_text(aes(label = sprintf("%.1f", Yield)), 
            position = position_dodge(width = dodge_width),
            vjust = 1.5, 
            color = "white", size = 4) +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "") +
  scale_y_continuous(breaks = seq(0, y_axis_limit, by = 4), limits = c(y_axis_lower_limit, y_axis_limit)) +
  theme_minimal() +
  theme(
    legend.position = "bottom",
    axis.text.x = element_text(size = 12),
    plot.margin = margin(t = 1, b = 2, l = 1, r = 1, unit = "lines"),  # Increased bottom margin
    panel.grid.major.x = element_blank(),
    panel.grid.minor.x = element_blank(),
    panel.background = element_rect(fill = "#00000080", colour = NA),
    plot.background = element_rect(fill = "#00000080", colour = NA),
    plot.title = element_text(colour = "white", size = 15, hjust = 0.5),
    axis.title.y = element_text(colour = "white", size = 12)
  ) +
  coord_cartesian(clip = 'off')  # Turn off clipping for the plot

# ... [Rest of your code for adding text labels and arrows]

# Execute the plot
print(p)
