rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))
  
  data <- data.table(data)[!is.na(yield_delta_mean)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  data$bar_width <- ifelse(data$MARKET == "RM100", 0.5, 0.99)

  # Adjust y-position for labels to ensure they are inside the bars
  data$text_position <- ifelse(data$yield_delta_mean >= 0,
                               data$yield_delta_mean + label_shift * min(ylim)/5,  # Adjust label position for positive bars
                               data$yield_delta_mean - label_shift * min(ylim)/5) # Adjust label position for negative bars

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
           aes(STAGE, yield_delta_mean, label = round(yield_delta_mean, 1), fill = CROP_TRAIT_TYPE_C)) +
      geom_bar(stat = "identity", position = position_dodge(width = 0.989), alpha = 0.7, aes(width = bar_width)) +
      geom_text(aes(y = text_position),
                position = position_dodge(width = 0.989), size = 4, color = "white",
                vjust = ifelse(data$yield_delta_mean >= 0, 1.5, -0.5)) +  # Adjust vertical justification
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
}
