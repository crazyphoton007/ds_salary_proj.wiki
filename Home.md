rm_yield_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Create all combinations of factors to ensure a consistent bar width
  complete_data <- expand.grid(
    STAGE = unique(data$STAGE),
    CROP_TRAIT_TYPE_C = unique(data$CROP_TRAIT_TYPE_C),
    MARKET = rm_group,  # Use rm_group for markets
    PROTECTION = unique(data$PROTECTION),
    stringsAsFactors = FALSE
  )
  
  # Join with original data to fill in missing combinations
  data <- left_join(complete_data, data, by = c("STAGE", "CROP_TRAIT_TYPE_C", "MARKET", "PROTECTION"))
  
  # Replace NA yield_delta_mean with 0 for plotting purposes
  data$yield_delta_mean[is.na(data$yield_delta_mean)] <- 0
  
  # Set the market levels and ensure STAGE is a factor with the desired levels
  data <- data.table(data)
  data[, `:=`(
    STAGE = factor(STAGE, levels = c("PS3", "PS4")),
    MARKET = factor(MARKET, levels = rm_group)
  )]
  
  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  
  # Plotting the data with modified theme and color scheme
  ggplot(data, aes(x = STAGE, y = yield_delta_mean, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.70), width = 0.7, alpha = 0.7) +
    geom_text(aes(label = ifelse(yield_delta_mean == 0, "", round(yield_delta_mean, 1))), 
              position = position_dodge(width = 0.75), size = 3, vjust = -0.25, color = "white") +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(
      values = c("Short" = "#149A40", "Tall" = "#81CFEB"),  # Adjusted color scheme
      labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
      name = NULL
    ) +
    facet_grid(MARKET ~ PROTECTION, scales = "free_x", space = "free_x") +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill = NA),
      strip.background = element_rect(colour = "black", fill = NA),
      panel.background = element_rect(fill = "#00000080", colour = NA),
      plot.background = element_rect(fill = "#00000080", colour = NA),
      panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
      panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
      panel.grid.major.x = element_blank(),
      panel.grid.minor.x = element_blank(),
      axis.text.x = element_text(angle = 90, hjust = 1, color = "black"),
      axis.text.y = element_text(color = "black"),
      axis.ticks.x = element_line(color = "black"),
      axis.title = element_blank(),
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )
}
