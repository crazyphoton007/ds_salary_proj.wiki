rm_winrate_protection_barplot(data = df_winrate_checks_protection_before, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = win_y_label_shift,
           
           ylim = win_y_range,
           facet_ncol = 2)


rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  # Ensure all factor combinations are present in the dataset
  complete_data <- expand.grid(
    STAGE = unique(data$STAGE),
    CROP_TRAIT_TYPE_C = unique(data$CROP_TRAIT_TYPE_C),
    MARKET = rm_group,  # Use rm_group for markets
    PROTECTION = unique(data$PROTECTION),
    stringsAsFactors = FALSE
  )
  
  data <- left_join(complete_data, data, by = c("STAGE", "CROP_TRAIT_TYPE_C", "MARKET", "PROTECTION"))
  

  data$win_rate[is.na(data$win_rate)] <- 0
  data$win_rate <- round(data$win_rate * 100, 1)
  

  data <- data.table(data)
  data[, `:=`(
    STAGE = factor(STAGE, levels = c("PS3", "PS4")),
    MARKET = factor(MARKET, levels = rm_group)
  )]
  

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  

  ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.989), width = 0.7, alpha = 0.7) +
    geom_text(aes(label = ifelse(win_rate == 0, "", win_rate)), 
              position = position_dodge(width = 0.75), size = 3, vjust = 1.2, color = "white") +
    facet_grid(MARKET ~ PROTECTION, scales = "free_x", space = "free_x") +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(
      values = c("Short" = "#149A40", "Tall" = "#81CFEB"),  # Adjusted color scheme
      labels = c("Short" = "Short Checks", "Tall" = "Tall Checks"),
      name = NULL
    ) +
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
