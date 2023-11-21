# ... [previous code] ...

# Adjust arrow size and length
arrow_length <- unit(0.2, "lines")  # Smaller arrowhead
line_length <- 1  # Longer line segment; adjust this value as needed

# Add arrows to the plot
p <- p + geom_segment(
  data = df,  # Ensure df is your data frame containing the categories and correct positions
  aes(x = as.numeric(Category), xend = as.numeric(Category), y = ystart, yend = yend),  # x based on Category
  arrow = arrow(type = "closed", length = arrow_length),  # Smaller arrowhead
  inherit.aes = FALSE,
  color = "white",
  position = position_dodge(width = dodge_width)
) + coord_flip()  # Flip coordinates if your categories are on the y-axis

# ... [rest of your code] ...

# Execute the plot
print(p)
