# Load the ggplot2 library
library(ggplot2)

# Your data frame creation code here...

# Define the colors with transparency for the categories
category_colors <- c("PS4" = "olivedrab2", "PS3" = "deepskyblue", "PS2.5" = "red")
category_colors_transparent <- adjustcolor(category_colors, alpha.f = 0.7)

# Adjust the dodge width and bar width
dodge_width <- 0.7  # Adjust for separation between groups
bar_width <- 0.7    # Adjust for the width of the bars

# Adjust the y-axis limits to make the bars appear shorter
y_axis_limit <- max(df$Yield) * 1.5  # Adjust the multiplier as needed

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
       fill = "Category") +
  scale_y_continuous(breaks = seq(0, y_axis_limit, by = 2), limits = c(0, y_axis_limit)) +
  theme_minimal() +
  theme(
    legend.position = "bottom",
    axis.text.x = element_text(size = 12),
    plot.margin = margin(t = 1, b = 1, l = 1, r = 1, unit = "lines"),
    panel.grid.major.x = element_blank(),
    panel.grid.minor.x = element_blank(),
    panel.background = element_rect(fill = "#00000080", colour = NA),
    plot.background = element_rect(fill = "#00000080", colour = NA),
    plot.title = element_text(colour = "white", size = 15, hjust = 0.5),
    axis.title.y = element_text(colour = "white", size = 12)
  )

# Add labels for each RM group with adjusted dodge width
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
