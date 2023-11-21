# ... [previous code] ...

# Define the start and end points for the arrows
arrow_data <- data.frame(
  RM_start = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  RM_end = c('100 RM', '105 RM', '110 RM', '115 RM', '120 RM', '95 RM'),  # Adjust end points as needed
  ypos = rep(-Inf, 6)
)

# Add arrows to the plot
p <- p + geom_segment(
  data = arrow_data,
  aes(x = RM_start, xend = RM_end, y = ypos, yend = ypos),  # Map the positions from arrow_data
  arrow = arrow(type = "closed", length = unit(0.15, "inches")),  # Customize the arrow appearance
  inherit.aes = FALSE,
  color = "white",
  position = position_dodge(width = dodge_width)
)

# ... [rest of your code] ...

# Execute the plot
print(p)
