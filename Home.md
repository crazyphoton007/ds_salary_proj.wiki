
rm_winrate_protection_barplot(data = df_winrate_checks_protection_before, rm_group = c("RM115", "RM110", "RM105", "RM100"), 
           label_shift = win_y_label_shift,
           
           ylim = win_y_range,
           facet_ncol = 2)

rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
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
  
  data$bar_width <- ifelse(data$MARKET == "RM100" & data$PROTECTION == "Above", 0.01, 0.29)
 
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
   ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C, group = CROP_TRAIT_TYPE_C)) +
  # geom_bar(stat="identity", position=position_dodge(width=1), width=1, color="lightgrey") + 
  # geom_text(aes(label=sprintf("%.1f", win_rate), group=CROP_TRAIT_TYPE_C), vjust=1.5, position=position_dodge(width=1)) +
  #     
   geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(x = STAGE, y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift), label=win_rate),
                position = position_dodge(width = 1), size = 3, color = "black") +
      coord_cartesian(ylim = ylim) +    
  facet_grid(MARKET ~ PROTECTION) + 
  theme_minimal() + 
  #labs(title="Visualization of Win Rate", y="Win Rate", x="Stage") +
  scale_fill_manual(values = c("Tall"="#99FF66", "Short" = "#149A40")) + # "Tall"="green", "Short" ="="orange"
  theme(strip.background = element_rect(fill = "lightgrey", colour = "black", size = 1), 
        panel.background = element_rect(fill = "lightgrey"), 
        panel.spacing = unit(1, "lines"), 
        panel.grid.major = element_blank(),
        panel.grid.minor = element_blank(),
        panel.border = element_rect(colour = "black", fill=NA, size=1))
  }
  
}