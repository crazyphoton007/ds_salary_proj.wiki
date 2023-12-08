rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  # ... [rest of the code remains the same up to the plotting part]

  # Define colors with transparency
  category_colors_transparent <- adjustcolor(c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB"), alpha.f = 0.7)

  # Plotting the data with transparent colors
  p <- ggplot(data = data, aes(x = STAGE, y = yield_advantage, fill = before_after_stage)) +
    geom_bar(stat = "identity", position = "dodge", colour = "white", alpha = 0.7) +
    geom_text(aes(label = ifelse(yield_advantage == 0, "", round(yield_advantage, 1))),
              position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - 0.5) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values = category_colors_transparent) +
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
    labs(y = "", x = "") +
    scale_x_discrete(breaks = desired_levels, expand = c(0, 0)) +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill=NA),
      strip.background = element_rect(colour = "black", fill = NA),
      panel.background = element_rect(fill = "#00000080", colour = NA), # Black and partially transparent panel background
      plot.background = element_rect(fill = "#00000080", colour = NA), # Black and partially transparent plot background
      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1, color = "white"),
      axis.text.y = element_text(color = "white")
    )

  # Print the plot
  print(p)
}

# Example usage (Replace this with your actual data and parameters):
# rm_yield_barplot(data = your_data_frame, 
#                  rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"),
#                  label_shift = 2, 
#                  ylim = c(0, 30), 
#                  facet_ncol = 2)
