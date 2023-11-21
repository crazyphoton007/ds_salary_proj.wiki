# ... [previous code] ...

# Define the start and end points for the arrows
arrow_data <- data.frame(
  x = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  xend = c('100 RM', '105 RM', '110 RM', '115 RM', '120 RM', '95 RM'), # Adjust xend as needed
  y = rep(-Inf, 6),
  yend = rep(-Inf, 6)
)

# Add arrows to the plot
p <- p + geom_segment(
  data = arrow_data,
  aes(x = RM, xend = RM, y = ypos, yend = ypos),  # Use the positions from arrow_data
  arrow = arrow(type = "closed", length = unit(0.15, "inches")),  # Customize the arrow appearance
  inherit.aes = FALSE,
  color = "white",
  position = position_dodge(width = dodge_width)
)

# ... [rest of your code] ...

# Execute the plot
print(p)
