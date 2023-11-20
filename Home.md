library(ggplot2)
library(dplyr)

# Assuming df_yield is already loaded and is the correct data frame.

df_yield_availability <- df_yield %>% 
  select(c(MARKET, EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT)) %>% 
  distinct() %>% 
  mutate(
    PLOT_HARVESTED_PCT = as.numeric(gsub("%", "", PLOT_HARVESTED_PCT, fixed = TRUE))
  )

# Plot the table with appearance adjustments
yield_plot <- ggplot(data = df_yield_availability, aes(EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT)) + 
  geom_bar(stat = "identity", fill = "#149A40", width = 0.7) + # Adjust width to match the first plot
  geom_text(aes(label = round(PLOT_HARVESTED_PCT, 1)), vjust = -0.3) + # Adjust text position as needed
  scale_y_continuous(breaks = seq(0, 90, 30), limits = c(0, 100)) +
  facet_wrap(~ MARKET, ncol = 2) + # Use two columns for facets as in the original plot
  theme_minimal(base_size = 14) + # Starting with a minimal theme
  theme(
    strip.text = element_text(size = 16, face = "bold"), # Adjust facet label text size and style to match the first plot
    plot.title = element_text(size = 20, face = "bold"), # Match title style of the first plot if applicable
    axis.text = element_text(color = "black"), # Axis text color
    axis.title = element_blank(), # No axis titles as per your plot
    panel.grid.major = element_line(color = "grey80"), # Major grid line color
    panel.grid.minor = element_blank(), # Minor grid lines removed
    plot.background = element_rect(fill = "white"), # Plot background color
    plot.margin = margin(10, 10, 10, 10) # Adjust plot margins to match the first plot
  ) +
  labs(y = "", x = "") # Keeping axis labels blank as in your code

# Print the plot
print(yield_plot)
