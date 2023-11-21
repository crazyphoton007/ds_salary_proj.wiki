# Define new arrow positions for horizontal arrows
arrow_positions <- data.frame(
  RM = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  xstart = rep(-0.35, 6),  # Adjust this value to align with the left side of the text
  xend = rep(0.35, 6),     # Adjust this value to align with the right side of the text
  y = rep(-1, 6)           # Position the arrow below the bars and above the "2026 2028" text
)

# Use geom_segment to draw arrows
p <- p + geom_segment(
  data = arrow_positions,  
  aes(x = as.numeric(as.factor(RM)) + xstart, 
      xend = as.numeric(as.factor(RM)) + xend, 
      y = y, 
      yend = y), 
  arrow = arrow(type = "closed", length = unit(0.2, "inches")),  
  inherit.aes = FALSE,
  color = "white",
  position = position_dodge(width = dodge_width)
)
