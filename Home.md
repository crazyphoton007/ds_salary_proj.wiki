rm_winrate_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol,  adv_stage = 'ND2024') {
  data <- data %>% 
  filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>% 
    mutate(win_rate = round(win_rate*100,1))
  
  data <- data.table(data)[!is.na(win_rate)]
  data[, STAGE := ifelse(is.na(STAGE), 'ND2024', as.character(STAGE))]
  data <- data %>%
     mutate(
    STAGE = factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", "ND2024"))
  )
  
  
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
       aes(STAGE, win_rate, label = win_rate, fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(x = STAGE, y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift), label=win_rate),
      position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = ylim) + 
    scale_fill_manual(name = "",
                    values=c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
    facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
    labs(y = "",
       x = "") + 
    theme(
    legend.position = ("bottom")
  )
  }
  
}