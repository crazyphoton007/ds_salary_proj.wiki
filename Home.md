rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  # Create all combinations of factors without before_after_stage
  complete_data <- expand.grid(
    STAGE = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage),
    MARKET = rm_group,
    stringsAsFactors = FALSE
  )

  # Join with original data without before_after_stage
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))

  # Handle missing values
  data$yield_advantage[is.na(data$yield_advantage)] <- 0

  # Convert to data.table and set factor levels
  data <- data.table(data)
  data[, `:=`(
    MARKET = factor(MARKET, levels = rm_group),
    STAGE = factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage))
  )]

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }

  # Plotting the data
  ggplot(data, aes(x = STAGE, y = yield_advantage, fill = STAGE)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.70), width = 0.9) +
    geom_text(aes(label = ifelse(yield_advantage == 0, "", round(yield_advantage, 1))),
              position = position_dodge(width = 0.75), size = 3, vjust = label_shift) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(values = c("PS1" = "#color1", "PS2" = "#color2", "PS2.5" = "#color3", "PS3" = "#color4", "PS4" = "#color5", adv_stage = "#color6")) +
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
    labs(y = "",
         x = "") +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      panel.border = element_rect(colour = "black", fill=NA), # Add border around the whole plot
      strip.background = element_rect(colour = "black", fill = NA) # Add border around the headers
    )
}
