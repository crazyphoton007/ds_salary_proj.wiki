rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  # Create all combinations of factors
  complete_data <- expand.grid(
    STAGE = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage),
    MARKET = rm_group,  # Use rm_group for markets
    stringsAsFactors = FALSE
  )
  
  # Join with original data to fill in missing combinations
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET"))
  
  # Replace NA yield_advantage with 0 for plotting purposes
  data$yield_advantage[is.na(data$yield_advantage)] <- 0

  # Filter for the desired MARKET and set factor levels
  data <- data %>%
    filter(MARKET %in% rm_group) %>% 
    mutate(
      MARKET = factor(MARKET, levels = rm_group),
      STAGE = factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage))
    )

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  
  # Plotting the data
  ggplot(data = data, aes(x = STAGE, y = yield_advantage, label = round(yield_advantage, 1), fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(y = if_else(yield_advantage >= 0, yield_advantage + label_shift, yield_advantage - label_shift)),
              position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values=c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
    facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
    labs(y = "", x = "") + 
    theme(legend.position = "bottom")
}


ggplot(data = data, aes(x = STAGE, y = yield_advantage, label = round(yield_advantage, 1), fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(y = if_else(yield_advantage >= 0, yield_advantage + label_shift, yield_advantage - label_shift)),
              position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "", values=c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
    facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
    labs(y = "", x = "") +
    scale_x_discrete(limits = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage)) + # Set x-axis limits
    theme(legend.position = "bottom")

