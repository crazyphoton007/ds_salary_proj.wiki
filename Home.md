rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  # Create all combinations of factors
  complete_data <- expand.grid(
    STAGE = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage),
    MARKET = rm_group,  # Use rm_group for markets
    stringsAsFactors = FALSE
  )
  
  # Join with original data to fill in missing combinations
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))
  
  # Filter for the desired MARKET and set factor levels
  data <- data %>%
    filter(MARKET %in% rm_group) %>% 
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      STAGE = factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage))
    )

  # Remove the rows where yield_advantage is NA, which are the placeholders from the join
  data <- data %>% filter(!is.na(yield_advantage))

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  
  # Plotting the data
  ggplot(data, aes(x = STAGE, y = yield_advantage, label = round(yield_advantage, 1), fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(y = if_else(yield_advantage >= 0, yield_advantage + label_shift, yield_advantage - label_shift)),
              position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values=c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
    facet_wrap(~ MARKET, ncol = facet_ncol) +
    labs(y = "", x = "") + 
    theme(legend.position = "bottom")
}

# Example usage:
# rm_yield_barplot(data = df_yield_common_checks_before_after, 
#                  rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"),
#                  label_shift = yield_y
