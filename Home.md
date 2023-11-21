# Assuming 'p' is your ggplot object from earlier

# Calculate the x position for the arrow to be placed in the center of the "95 RM" group
# This assumes that your RM factor levels are ordered and spaced regularly
x_pos <- which(levels(df$RM) == "95 RM")

# Define the y position for the arrow to be just above the "2026 2028" text
arrow_y_start <- -0.2  # Start the arrow slightly below the y-axis
arrow_y_end <- -0.1    # End the arrow just above the "2026 2028" text

# Add the arrow using annotate
p <- p + annotate(
  geom = "segment", 
  x = x_pos, xend = x_pos, 
  y = arrow_y_start, yend = arrow_y_end,
  arrow = arrow(type = "closed", length = unit(0.2, "inches")),
  color = "white"
)

# Execute the plot
print(p)
