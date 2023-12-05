rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))
  
  data <- data.table(data)[!is.na(yield_delta_mean)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  # Adding a column for conditional bar widths, narrower for RM100
  data$bar_width <- ifelse(data$MARKET == "RM100", 0.5, 0.99)

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
           aes(STAGE, yield_delta_mean, label = round(yield_delta_mean, 1), fill = CROP_TRAIT_TYPE_C)) + 
      geom_bar(stat = "identity", position = "dodge", aes(width = bar_width)) + # Using bar_width here
      geom_text(aes(x = STAGE, y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)),
                position = position_dodge(width = 1), size = 3, color = "black") +
      coord_cartesian(ylim = ylim) +
      scale_fill_manual(name="", 
                        labels=c("Short"="Short Checks","Tall"="Tall Checks"),
                        values=c("Short" = "#00A5CF", "Tall" = "#29BF12"))+ # Adjusted colors
      ylab("YLD Delta")+
      facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
      labs(y = "",
           x = "") + 
      theme(
        legend.position = ("bottom")
      )
  }
}
