# Define new arrow positions for downward arrows
arrow_positions <- data.frame(
  RM = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  xstart = rep(0, 6),  # Start of arrow on the x-axis
  xend = rep(0.7, 6),  # End of arrow on the x-axis (adjust as needed)
  ystart = rep(10, 6), # Start of arrow on the y-axis (adjust to align with text)
  yend = rep(10, 6)    # End of arrow on the y-axis (keep same as ystart for straight arrow)
)

# Use geom_segment to draw arrows
p <- p + geom_segment(
  data = arrow_positions,  
  aes(x = RM, xend = xend, y = ystart, yend = yend), 
  arrow = arrow(type = "closed", length = arrow_length),  
  inherit.aes = FALSE,
  color = "white",
  position = position_dodge(width = dodge_width)
)
