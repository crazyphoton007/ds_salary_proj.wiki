# ... [previous code] ...

# Define the positions for the arrows
arrow_positions <- data.frame(
  RM = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  ystart = rep(-0.5, 6),  # Adjust these values based on where you want the arrow to start
  yend = rep(0.5, 6)      # Adjust these values based on where you want the arrow to end
)

# Add arrows to the plot
p <- p + geom_segment(
  data = arrow_positions,
  aes(x = RM, xend = RM, y = ystart, yend = yend),  # Use the positions from arrow_positions
  arrow = arrow(type = "closed", length = unit(0.2, "inches")),  # Customize the arrow appearance
  inherit.aes = FALSE,
  color = "white",
  position = position_dodge(width = dodge_width)
)

# ... [rest of your code] ...

# Execute the plot
print(p)
