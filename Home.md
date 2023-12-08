rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  # ... [rest of the code remains the same up to the theme setting part]

  # Plotting the data with updated theme settings to remove vertical grid lines
  p <- ggplot(data = data, aes(x = STAGE, y = yield_advantage, fill = before_after_stage)) +
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(label = ifelse(yield_advantage == 0, "", round(yield_advantage, 1))),
              position = position_dodge(width = 1), size = 3, color = "black", vjust = label_shift - 0.5) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values = c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) +
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
    labs(y = "", x = "") +
    scale_x_discrete(breaks = desired_levels, expand = c(0, 0)) +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill=NA),
      strip.background = element_rect(colour = "black", fill = NA),
      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1),
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )

  # Print the plot
  print(p)
}

# Example usage (Replace this with your actual data and parameters):
# rm_yield_barplot(data = your_data_frame, 
#                  rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"),
#
