rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Ensure all factor combinations are present in the dataset
  complete_data <- expand.grid(
    STAGE = unique(data$STAGE),
    CROP_TRAIT_TYPE_C = unique(data$CROP_TRAIT_TYPE_C),
    MARKET = rm_group,  # Use rm_group for markets
    PROTECTION = unique(data$PROTECTION),
    stringsAsFactors = FALSE
  )
  
  # Join with original data to fill in missing combinations with NA
  data <- left_join(complete_data, data, by = c("STAGE", "CROP_TRAIT_TYPE_C", "MARKET", "PROTECTION"))
  
  # Replace NA win_rate with 0 for plotting purposes
  data$win_rate[is.na(data$win_rate)] <- 0
  data$win_rate <- round(data$win_rate * 100, 1)
  
  # Convert to a data table and set factor levels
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

  # Applying theme and aesthetics from rm_winrate_barplot
  ggplot(data, aes(STAGE, win_rate, label = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.5), alpha = 0.7, aes(width = ifelse(MARKET == "RM100", 0.5, 0.99))) +
    geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
              position = position_dodge(width = 0.5), size = 3, color = "white", vjust = label_shift - (2.5)) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(
      values = c("Short" = "#149A40", "Tall" = "#81CFEB"),
      labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
      name = NULL
    ) +
    facet_wrap(~ MARKET, ncol = facet_ncol) +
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
    ) +
    labs(y = "", x = "")
}
