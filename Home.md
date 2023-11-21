# Assuming df is your original data frame and it has a column 'Category' for the x-axis

# Add the y positions for the start and end of the arrows directly in the data frame
df$ystart <- -0.5  # Set this value to the appropriate start position for your arrows
df$yend <- 0.5  # Set this value to the appropriate end position for your arrows

# Now, use df for the geom_segment call
p <- p + geom_segment(
  data = df,  # The data frame including ystart and yend
  aes(x = Category, xend = Category, y = ystart, yend = yend),  # Mapping the x and y positions
  arrow = arrow(type = "closed", length = unit(0.2, "lines")),  # Adjust arrow size as needed
  inherit.aes = FALSE,
  color = "white"
) + coord_flip()  # Flip coordinates if your categories are on the y-axis and you want horizontal arrows

# ... [rest of your code] ...

# Execute the plot
print(p)
