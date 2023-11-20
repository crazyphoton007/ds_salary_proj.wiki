# Load the ggplot2 library
library(ggplot2)

# Your previous data frame creation code here...

# Define the colors for the categories
category_colors <- c("PS4" = "blue", "PS3" = "darkgrey", "PS2.5" = "lightblue")

# Create the bar plot
p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.95)) +
  scale_fill_manual(values = category_colors) +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "Category") +
  theme_minimal() +
  theme(
    legend.position = "bottom",
    axis.ticks.x = element_blank(), # Optionally hide the x-axis ticks
    axis.text.x = element_text(angle = 45, hjust = 1), # Keep the x-axis labels and set their angle
    plot.margin = margin(t = 1, b = 1, l = 1, r = 1, unit = "lines"),
    panel.grid.major.x = element_blank(), # Remove vertical grid lines
    panel.grid.minor.x = element_blank()  # Remove minor vertical grid lines if present
  )

# Add labels for each RM group
dodge_width <- 0.95
label_positions <- data.frame(
  RM = rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), 2),
  ypos = rep(-1, 12)
)

p <- p + geom_text(
  data = label_positions, 
  aes(x = RM, y = ypos, label = "2026 to 2028"), 
  inherit.aes = FALSE, 
  vjust = 1, 
  size = 3.5, 
  angle = 0, 
  color = "black",
  position = position_dodge(width = dodge_width)
)

# Execute the plot
print(p)
