# Adjust your plot code as normal up to before where you'd add the arrow...

# Execute the plot
print(p)

# Annotate with an arrow
p <- p + annotate("segment", x = as.numeric(factor("95 RM", levels = all_levels)), 
                  xend = as.numeric(factor("95 RM", levels = all_levels)), 
                  y = -0.1, yend = -0.01, 
                  colour = "white", 
                  size = 0.5, 
                  arrow = arrow(type = "closed", length = unit(0.2, "inches")))

# Now re-print the plot
print(p)
