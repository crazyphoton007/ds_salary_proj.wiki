# Assuming p is your ggplot object from earlier

# Calculate the y position for the arrow to be just above the "2026 2028" text
arrow_y_start <- -0.2  # Start the arrow slightly below the bars
arrow_y_end <- -0.1    # End the arrow just above the "2026 2028" text

# Modify the geom_segment call to draw the arrow
p <- p + geom_segment(
  aes(x = as.numeric(RM), xend = as.numeric(RM), y = arrow_y_start, yend = arrow_y_end),
  arrow = arrow(type = "closed", length = arrow_length),
  data = label_positions,  # Ensure label_positions has the correct 'RM' factor levels
  inherit.aes = FALSE,
  color = "white"
)

# Execute the plot
print(p)
