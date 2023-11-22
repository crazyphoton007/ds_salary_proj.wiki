rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Filter data and adjust factors
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(MARKET = factor(MARKET, levels = rm_group),
           STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  # Convert to data.table and remove NA values for yield_delta_mean
  data <- data.table(data)[!is.na(yield_delta_mean),]

  # Check for data availability
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return(NULL)  # Exit the function if no data is available
  }

  # Calculate label positions outside ggplot
  data[, label_pos := if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)]

  # Create the plot
  ggplot(data, aes(STAGE, yield_delta_mean, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = "dodge", width = 0.98, color = "black") +
    geom_text(aes(label = round(yield_delta_mean, 1), y = label_pos), 
              position = position_dodge(width = 0.7), size = 3.5, color = "black",
              vjust = if_else(yield_delta_mean >= 0, -0.3, 2.5)) +  # Use the label_pos for vertical adjustment
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(values=c("lightblue", "royalblue3")) +
    facet_wrap(~ MARKET, ncol = facet_ncol) +
    labs(y = "", x = "") +
    theme_minimal(base_size = 14) +
    theme(
      strip.background = element_rect(fill = "white"),
      strip.text = element_text(size = 16, face = "bold"),
      panel.background = element_rect(fill = "white"),
      panel.grid.major.y = element_line(color = "grey90", size = 0.2),
      panel.grid.minor.y = element_blank(),
      panel.grid.major.x = element_blank(),
      axis.text.x = element_text(color = "black"),
      axis.text.y = element_text(color = "black"),
      axis.ticks.x = element_line(color = "black"),
      axis.title = element_blank(),
      plot.margin = margin(5, 5, 5, 5),
      legend.position = "none"
    )
}

# You would call the function with the appropriate parameters like so:
# rm_yield_barplot(your_data_frame, c("RM115", "RM110", "RM105", "RM100"), 5, c(-40, 80), 4)
