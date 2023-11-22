# plot function for yield advantage
rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))
  
  data <- data.table(data)[!is.na(yield_delta_mean)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(
      STAGE = factor(STAGE, levels = c("PS3", "PS4"))
    )
  
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data, aes(STAGE, yield_delta_mean, label = round(yield_delta_mean, 1), fill = CROP_TRAIT_TYPE_C)) + 
      geom_bar(stat = "identity", position = "dodge") +
      geom_text(aes(x = STAGE, y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)),
                position = position_dodge(width = 1), size = 3, color = "black") +
      coord_cartesian(ylim = ylim) +
      scale_fill_manual(name="", 
                        labels=c("Short"="Short Checks","Tall"="Tall Checks"),
                        values=c("Short" = "#FF6347","Tall"= "#4682B4"))+  # Changed color scheme
      ylab("YLD Delta")+
      facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
      labs(y = "", x = "") + 
      theme_minimal() +  # Changed theme
      theme(
        legend.position = "bottom",
        axis.text.x = element_text(angle = 45, hjust = 1),  # Adjusted text angle for x-axis labels
        plot.title = element_text(hjust = 0.5, size = 14)   # Adjusted plot title appearance
      )
  }
}
