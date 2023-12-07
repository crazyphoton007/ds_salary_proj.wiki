rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  # Create all combinations of factors
  complete_data <- expand.grid(
    STAGE = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage),
    MARKET = rm_group,  # Use rm_group for markets
    stringsAsFactors = FALSE
  )
  
  # Join with original data to fill in missing combinations
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))
  
  # Remove rows that are only in complete_data and not in the original data
  data <- data %>%
    mutate(yield_advantage_exist = !is.na(yield_advantage)) %>%
    complete(MARKET, STAGE) %>%
    filter(yield_advantage_exist) %>%
    select(-yield_advantage_exist)

  # Set the market and stage factors with the correct levels
  data$MARKET <- factor(data$MARKET, levels = rm_group)
  data$STAGE <- factor(data$STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage))

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  
  # Plotting the data
  ggplot(data, aes(x = STAGE, y = yield_advantage, label = round(yield_advantage, 1), fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = position_dodge(width = 0.75), width = 0.7) +
    geom_text(aes(y = if_else(yield_advantage >= 0, yield_advantage + label_shift, yield_advantage - label_shift)),
              position = position_dodge(width = 0.75), size = 3, color = "black", vjust = -0.25) +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values=c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
    facet_wrap(~ MARKET, ncol = facet_ncol) +
    labs(y = "", x = "") + 
    theme(legend.position = "bottom")
}

# Example usage:
# rm_yield_barplot(data = df_yield_common_checks_before_after, 
#                  rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"),
#                  label_shift = yield_y_label_shift,
#                  ylim = yield_y_range,
#                  facet_ncol = 2)



********************************

