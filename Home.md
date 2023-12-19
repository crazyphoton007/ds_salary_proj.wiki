rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))
  
  data <- data.table(data)[!is.na(yield_delta_mean)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  data$bar_width <- ifelse(data$MARKET == "RM100", 0.5, 0.99)

  # Calculate y-position for labels
  data$text_position <- ifelse(data$yield_delta_mean >= 0, 
                               data$yield_delta_mean + label_shift, 
                               data$yield_delta_mean - label_shift)

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
           aes(STAGE, yield_delta_mean, label = round(yield_delta_mean, 1), fill = CROP_TRAIT_TYPE_C)) +
      geom_bar(stat = "identity", position = "dodge", alpha = 0.7, aes(width = bar_width)) +
      geom_text(aes(y = text_position), 
                position = position_dodge(width = 1), size = 5, color = "black", 
                vjust = ifelse(data$yield_delta_mean >= 0, -0.5, 1.5)) +
      coord_cartesian(ylim = ylim) +
      scale_fill_manual(name="", 
                        labels=c("Short"="Short Checks","Tall"="Tall Checks"),
                        values=c("Short" = "#00A5CF", "Tall" = "#29BF12")) +
      ylab("YLD Delta") +
      facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
      labs(y = "", x = "") +
      theme_minimal(base_size = 14) +
      theme(
        strip.background = element_rect(fill = "white"),
        strip.text = element_text(size = 16, face = "bold"),
        panel.background = element_rect(fill = "white"),
        panel.grid.major.y = element_line(color = "grey90", size = 0.2),
        panel.grid.minor.y = element_blank(),
        panel.grid.major.x = element_blank(),
        axis.text.x = element_text(color = "black"),
        axis.text.y = element_text(color = "black"),
        axis.ticks.x = element_line(color = "black"),
        axis.title = element_blank(),
        plot.margin = margin(5, 5, 5, 5),
        legend.position = "bottom"
      )
  }
}

# Ensure that 'label_shift' and other necessary variables are defined before using this function
