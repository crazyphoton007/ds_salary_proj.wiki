# Assuming 'p' is your ggplot object from earlier

# Define the position of the arrow
# Note: Adjust the y-coordinates as needed based on the actual positions in your plot
arrow_ypos <- -0.3  # This should be just below the y position of the "2026 2028" text

# Add the arrow using geom_segment
# Assuming 'label_positions' is a dataframe with appropriate 'RM' values
p <- p + geom_segment(
  data = label_positions,
  aes(x = as.numeric(RM), xend = as.numeric(RM), y = arrow_ypos, yend = arrow_ypos + 0.2),
  arrow = arrow(type = "closed", length = unit(0.2, "inches")),  # Adjust the size of the arrowhead
  inherit.aes = FALSE,
  color = "white",
  size = 1,  # Adjust line size as needed
  position = position_dodge(width = dodge_width)
)

# Execute the plot
print(p)
