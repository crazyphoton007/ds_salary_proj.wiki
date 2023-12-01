rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>% 
    mutate(win_rate = round(win_rate*100,1))
  
  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(
      STAGE = factor(STAGE, levels = c("PS3", "PS4"))
    )
  
  
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
           aes(STAGE, win_rate, label = win_rate, fill = CROP_TRAIT_TYPE_C)) + 
      geom_bar(stat = "identity", position = "dodge") +
      geom_text(aes(x = STAGE, y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift), label=win_rate),
                position = position_dodge(width = 1), size = 3, color = "black") +
      coord_cartesian(ylim = ylim) + 
      scale_fill_manual(name = "",
                        labels=c("Short"="Short Checks", "Tall"="Tall Checks"),
                        values=c("Short" = "#149A40", "Tall"= "#81CFEB")) + 
      facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
      labs(y = "",
           x = "") + 
      theme(
        legend.position = ("bottom")
      )
  }
  
}



rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>%
    mutate(win_rate = round(win_rate*100,1))

  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(
      STAGE = factor(STAGE, levels = c("PS3", "PS4"))
    )

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
           aes(STAGE, win_rate, label = win_rate, fill = CROP_TRAIT_TYPE_C)) +
      geom_bar(stat = "identity", position = "dodge", width = 0.98, color = "black") +
      geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
                position = position_dodge(width = 0.7), size = 3.5, color = "black", vjust = -0.3) +
      coord_cartesian(ylim = ylim) +
      # scale_fill_manual(values=c("lightblue", "royalblue3")) +
      
      scale_fill_manual(name = "",
                        labels=c("Short"="Short Checks", "Tall"="Tall Checks"),
                        values=c("Short" = "#00A5CF", "Tall"= "#29BF12")) +
      
      facet_wrap(~ MARKET, ncol = facet_ncol) +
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
        legend.position = "none"
      )
  }
}



