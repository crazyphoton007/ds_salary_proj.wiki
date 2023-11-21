# Load the ggplot2 library
library(ggplot2)

# Your data frame creation code here...

# Define the colors with transparency for the categories
category_colors <- c("PS4" = "olivedrab2", "PS3" = "deepskyblue", "PS2.5" = "red")
category_colors_transparent <- adjustcolor(category_colors, alpha.f = 0.7)

# Adjust the dodge width and bar width
dodge_width <- 0.7  # Adjust for separation between groups
bar_width <- 0.7    # Adjust for the width of the bars



arrow_data <- data.frame(
  x = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  xend = c('100 RM', '105 RM', '110 RM', '115 RM', '120 RM', '95 RM'), # Adjust xend as needed
  y = rep(-Inf, 6),
  yend = rep(-Inf, 6)
)

# Create the bar plot with adjusted bar width and separation
p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = dodge_width), colour = "white", alpha = 0.7, width = bar_width) +
  scale_fill_manual(values = category_colors_transparent) +
  geom_text(aes(label = sprintf("%.1f", Yield)), 
            position = position_dodge(width = dodge_width),
            vjust = 1.5, 
            color = "white", size = 4) +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "Category") +
  scale_y_continuous(breaks = seq(0, y_axis_limit, by = 4), limits = c(0, y_axis_limit)) +
  theme_minimal() +
  theme(
    legend.position = "bottom",
    axis.text.x = element_text(size = 12),
    plot.margin = margin(t = 1, b = 1, l = 1, r = 1, unit = "lines"),
    panel.grid.major.x = element_blank(),
    panel.grid.minor.x = element_blank(),
    panel.background = element_rect(fill = "#00000080", colour = NA),
    plot.background = element_rect(fill = "#00000080", colour = NA),
    plot.title = element_text(colour = "white", size = 15, hjust = 0.5),
    axis.title.y = element_text(colour = "white", size = 12)
  )

# Adjust the y-axis limits to make the bars appear shorter
y_axis_limit <- max(df$Yield) * 1.5  # Adjust the multiplier as needed

# Add labels for each RM group with adjusted dodge width
label_positions <- data.frame(
  RM = rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), 2),
  ypos = rep(-Inf, 12)
)

arrow_positions <- data.frame(
  RM = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  ystart = rep(0, 6),  # Adjust these values based on where you want the arrow to start
  yend = rep(0.7, 6)      # Adjust these values based on where you want the arrow to end
)

arrow_length <- unit(0.2, "lines")  # Smaller arrowhead
line_length <- 1  # Longer line segment; adjust this value as needed

p <- p + geom_text(
  data = label_positions,
  aes(x = RM, y = ypos, label = "2026            2028"),
  inherit.aes = FALSE,
  vjust = -0.5,
  size = 3.5,
  angle = 0,
  color = "White",
  position = position_dodge(width = dodge_width)
)



p <- p + geom_segment(
  data = df,  # Ensure df is your data frame containing the categories and correct positions
  aes(x = as.numeric(Category), xend = as.numeric(Category), y = ystart, yend = yend),  # x based on Category
  arrow = arrow(type = "closed", length = arrow_length),  # Smaller arrowhead
  inherit.aes = FALSE,
  color = "white",
  position = position_dodge(width = dodge_width)
) + coord_flip()  # Flip coordinates if your categories are on the y-axis



# Execute the plot
print(p)
