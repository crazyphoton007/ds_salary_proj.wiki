library(ggplot2)
library(dplyr)

# Assuming df_yield is already loaded and is the correct data frame.

df_yield_availability <- df_yield %>% 
  select(c(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT)) %>% 
  distinct() %>% 
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = TRUE))
  )

# Plot the table with appearance adjustments to match the provided image
yield_plot <- ggplot(data = df_yield_availability, aes(EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT)) + 
  geom_bar(stat = "identity", fill = "#ADD8E6", width = 0.7) + # Use light blue for bars
  geom_text(aes(label = round(PLOT_HARVESTED_PCT, 1)), vjust = -0.3) + # Adjust text position as needed
  scale_y_continuous(breaks = seq(0, 90, 10), limits = c(0, 100)) + # Adjust the y breaks to match the image
  facet_wrap(~ MARKET, ncol = 1) + # One column for facets to have separate rectangles for each RM
  theme_minimal(base_size = 14) + # Starting with a minimal theme
  theme(
    strip.background = element_rect(fill = "white"), # White background for facet labels
    strip.text = element_text(size = 16, face = "bold"), # Adjust facet label text size and style
    panel.background = element_rect(fill = "white"), # White plot background
    panel.grid.major.y = element_line(color = "grey90", size = 0.2), # Light grey for horizontal grid lines
    panel.grid.minor.y = element_blank(), # Remove minor y grid lines
    panel.grid.major.x = element_blank(), # Remove vertical grid lines
    axis.text.x = element_blank(), # Remove x axis text if not needed
    axis.text.y = element_text(color = "black"), # Black y axis text
    axis.ticks.x = element_blank(), # Remove x axis ticks if not needed
    axis.title = element_blank(), # Remove axis titles
    plot.margin = margin(5, 5, 5, 5) # Adjust plot margins as needed
  ) +
  labs(y = "", x = "") # Keep axis labels blank

# Print the plot
print(yield_plot)
