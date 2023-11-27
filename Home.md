df_2026 <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = '2026',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)

df_2028 <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = '2028',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)

# Combine the dataframes
df <- rbind(df_2026, df_2028)

# Load the ggplot2 library
library(ggplot2)

# Define the colors with transparency for the categories
category_colors <- c("PS4" = "olivedrab2", "PS3" = "deepskyblue", "PS2.5" = "red")
category_colors_transparent <- adjustcolor(category_colors, alpha.f = 0.7)

# Adjust the dodge width and bar width
dodge_width <- 0.7
bar_width <- 0.7

# Adjust the y-axis limits to make the bars appear shorter and to include negative values for arrows
y_axis_limit <- max(df$Yield) * 1.5
y_axis_lower_limit <- -1  # Include space for the arrows below the x-axis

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
       fill = "") +
  scale_y_continuous(breaks = seq(0, y_axis_limit, by = 4), limits = c(y_axis_lower_limit, y_axis_limit)) +
  theme_minimal() +
  theme(
    legend.position = "bottom",
    axis.text.x = element_text(size = 12),
    plot.margin = margin(t = 1, b = 2, l = 1, r = 1, unit = "lines"),  # Increased bottom margin
    panel.grid.major.x = element_blank(),
    panel.grid.minor.x = element_blank(),
    panel.background = element_rect(fill = "#00000080", colour = NA),
    plot.background = element_rect(fill = "#00000080", colour = NA),
    plot.title = element_text(colour = "white", size = 15, hjust = 0.5),
    axis.title.y = element_text(colour = "white", size = 12),
    
  ) +
  
  coord_cartesian(clip = 'off')

p <- p + geom_text(
  data = label_positions,
  aes(x = RM, y = -1, label = " 2026                2028"),
  inherit.aes = FALSE,
  vjust = -1,
  size = 3.5,
  angle = 0,
  color = "White",
  position = position_dodge(width = -0.5)
)

# Define arrow positions with new y-axis limits considered
arrow_positions <- data.frame(
  RM = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  y = rep(y_axis_lower_limit + 0.5, 6),  # Position arrows 0.5 units above the lower limit
  
  
  xstart = rep(-0.15, 6),  # Adjust this value to align with the left side of the text
  xend = rep(0.15, 6),     # Adjust this value to align with the right side of the text
  y = rep(-1, 6)           # Position the arrow below the bars and above the "2026 2028" text
  )


# Add arrows using the arrow_positions dataframe
p <- p + geom_segment(
  data = arrow_positions,  
  aes(x = as.numeric(as.factor(RM)) + xstart, 
      xend = as.numeric(as.factor(RM)) + xend, 
      y = y, 
      yend = y), 
  arrow = arrow(type = "closed", length = unit(0.08, "inches")),  
  inherit.aes = FALSE,
  color = "grey",
  position = position_dodge(width = dodge_width)
)

# Execute the plot
print(p)

Error in fortify(data) : object 'label_positions' not found

df_2026 <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = '2026',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)

df_2028 <- data.frame(
  RM = factor(rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), each = 3),
              levels = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM')),
  Year = '2028',
  Yield = c(7.4, 9.7, 8.6, 9.2, 4.0, 9.4, 6.2, 11.8, 4.9, 10.4, 2.4, 3.8, 0.2, 6.4, 6.4, 4.2, 7.4, 7.7),
  Category = rep(c('PS4', 'PS3', 'PS2.5'), 6)
)


df <- rbind(df_2026, df_2028)


library(ggplot2)


################## Define the colors with transparency for the categories ###################################
category_colors <- c("PS4" = "olivedrab2", "PS3" = "deepskyblue", "PS2.5" = "red")
category_colors_transparent <- adjustcolor(category_colors, alpha.f = 0.7)

######################## Adjust the dodge width and bar width
dodge_width <- 0.7  
bar_width <- 0.7    

y_axis_limit <- max(df$Yield) * 1.5 


p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = dodge_width), colour = "white", alpha = 0.7, width = bar_width) +
  scale_fill_manual(values = category_colors_transparent) +
  geom_text(aes(label = sprintf("%.1f", Yield)), 
            position = position_dodge(width = dodge_width),
            vjust = 1.5, 
            color = "white", size = 4) +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       y = "Yield (YLD_BE [bu/ac])",
       fill = " ") +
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

label_positions <- data.frame(
  RM = rep(c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'), 2),
  ypos = rep(-Inf, 12)
)

# Define arrow positions
arrow_positions <- data.frame(
  RM = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  ystart = rep(0, 6),  
  yend = rep(0.7, 6)  
)

p <- p + geom_text(
  data = label_positions,
  aes(x = RM, y = ypos, label = "2026                2028"),
  inherit.aes = FALSE,
  vjust = -0.5,
  size = 3.5,
  angle = 0,
  color = "White",
  position = position_dodge(width = -0.5)
)

arrow_length <- unit(0.1, "lines")  

arrow_positions <- data.frame(
  RM = c('95 RM', '100 RM', '105 RM', '110 RM', '115 RM', '120 RM'),
  xstart = rep(-0.45, 6), 
  xend = rep(0.15, 6),     
  y = rep(0, 6)           
)


p <- p + geom_segment(
  data = arrow_positions,  
  aes(x = as.numeric(as.factor(RM)) + xstart, 
      xend = as.numeric(as.factor(RM)) + xend, 
      y = y, 
      yend = y), 
  arrow = arrow(type = "closed", length = unit(0.09, "inches")),  
  inherit.aes = FALSE,
  color = "green",
  position = position_dodge(width = dodge_width)
)

print(p)

