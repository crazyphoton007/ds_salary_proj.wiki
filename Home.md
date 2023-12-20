if(params$data_input == "blup") {
 df_yield_to_use = df_yield
}

df_yield_to_use.unique <- df_yield_to_use[TRAIT_CODE == "GYLD_BE", list(MARKET, PRODUCT_STAGE_H, ADV_STATUS, PEDIGREE_NON_RIB_H, PEDIGREE_NON_RIB_C, CROP_TRAIT_TYPE_C, YIELD_ADVANTAGE, TRAIT_VALUE_DIFF)]
setkey(df_yield_to_use.unique, NULL)
df_yield_to_use.unique <- unique(df_yield_to_use.unique)

df_winrate_checks_before <- df_yield_to_use.unique[ , .(win_rate = mean(YIELD_ADVANTAGE)), by = c('MARKET', 'PRODUCT_STAGE_H', 'CROP_TRAIT_TYPE_C')]
df_winrate_checks_after <- df_yield_to_use.unique[ADV_STATUS %in% c('PS3', 'PS4'), .(win_rate = mean(YIELD_ADVANTAGE)), by = c('MARKET', 'ADV_STATUS', 'CROP_TRAIT_TYPE_C')]
setnames(df_winrate_checks_before, 'PRODUCT_STAGE_H', 'STAGE')
setnames(df_winrate_checks_after, 'ADV_STATUS', 'STAGE')
 
 
df_yield_checks_before <- df_yield_to_use.unique[ , .(yield_delta_mean = mean(TRAIT_VALUE_DIFF)), by = c('MARKET', 'PRODUCT_STAGE_H', 'CROP_TRAIT_TYPE_C')]
df_yield_checks_after <- df_yield_to_use.unique[ADV_STATUS %in% c('PS2', 'PS2.5', 'PS3', 'PS4'), .(yield_delta_mean = mean(TRAIT_VALUE_DIFF)), by = c('MARKET', 'ADV_STATUS', 'CROP_TRAIT_TYPE_C')]
setnames(df_yield_checks_before, 'PRODUCT_STAGE_H', 'STAGE')
setnames(df_yield_checks_after, 'ADV_STATUS', 'STAGE')



rm_winrate_barplot(data = df_winrate_checks_before, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)


rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>%
    filter(MARKET %in% rm_group) %>%
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>%
    mutate(win_rate = round(win_rate * 100, 1))

  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(STAGE = factor(STAGE, levels = c("PS3", "PS4")))

  data$bar_width <- ifelse(data$MARKET == "RM100", 0.5, 0.99)
  
  bar_dodge_width <- 0.989
  text_dodge_width <- bar_dodge_width

  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data, aes(STAGE, win_rate, label = win_rate, fill = CROP_TRAIT_TYPE_C)) +
      geom_bar(stat = "identity", position = position_dodge(width = bar_dodge_width), alpha = 0.7, aes(width = bar_width)) + 
      geom_text(aes(y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift)),
                position = position_dodge(width = text_dodge_width), size = 3, color = "white", vjust = label_shift - (0.4)) + 
      coord_cartesian(ylim = ylim) +
      scale_fill_manual(
        values = c("Short" = "#149A40", "Tall" = "#81CFEB"),  # Adjusted color scheme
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