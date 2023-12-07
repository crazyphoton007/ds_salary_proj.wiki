rm_yield_protection_barplot(data = df_yield_checks_protection_before, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = yield_y_label_shift,
           ylim = yield_y_range,
           facet_ncol = 2)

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
  
  # Plotting the data
  ggplot(data, aes(x = STAGE, y = yield_delta_mean, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.70), width = 0.7) +
    geom_text(aes(label = ifelse(yield_delta_mean == 0, "", round(yield_delta_mean, 1))), 
              position = position_dodge(width = 0.75), size = 3, vjust = -0.25) +
    coord_cartesian(ylim = ylim) +
    facet_grid(MARKET ~ PROTECTION, scales = "free_x", space = "free_x") +
    theme_minimal() +
    scale_fill_manual(values = c("Tall" = "#29BF12", "Short" = "#00A5CF")) +
    theme(
      strip.background = element_rect(fill = "white", colour = "black", size = 1),
      strip.text = element_text(size = 16, face = "bold"),
      panel.background = element_rect(fill = "white"),
      panel.spacing = unit(1, "lines"),
      panel.grid.major = element_blank(),
      panel.grid.minor = element_blank(),
      panel.border = element_rect(colour = "black", fill = NA, size = 1),
      axis.text.x = element_text(angle = 45, hjust = 1)
    )
}