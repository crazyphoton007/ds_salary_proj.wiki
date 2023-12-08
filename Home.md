rm_winrate_protection_barplot(data = df_winrate_protection_pioneer_after, rm_group = c("RM090", "RM085", "RM080", "RM075", "RM070"), label_shift = win_y_label_shift, ylim = win_y_range, facet_ncol = 2, before_advancement = F)


rm_winrate_protection_barplot(data = df_winrate_protection_pioneer_before, rm_group = c("RM090", "RM085", "RM080", "RM075", "RM070"), label_shift = win_y_label_shift, ylim = win_y_range, facet_ncol = 2)

rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = T) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>% 
    mutate(winrate = round(winrate*100,1))

  if (before_advancement) {
    if (nrow(data) == 0) {
      print(paste("No before advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      ggplot(data = data, aes(PRODUCT_STAGE_H, winrate, label = winrate, fill = PROTECTION_H)) + 
        geom_bar(stat = "identity", colour = "white", position = "dodge") +
        geom_text(aes(x = PRODUCT_STAGE_H, y = if_else(winrate >= 0, winrate + label_shift, winrate - label_shift), label = winrate),
                  position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - (-0.4)) +
        coord_cartesian(ylim = ylim) +
        scale_fill_manual(name = "", values = c("CONV" = "#FFBD33", "Above+Below" = "#00A5CF", "Above" = "#29BF12")) + 
        facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
        labs(y = "", x = "") +
        theme_minimal() +
        theme(
          legend.position = "bottom",
          panel.border = element_rect(colour = "black", fill=NA),
          strip.background = element_rect(colour = "black", fill = NA),
          panel.background = element_rect(fill = "#00000080", colour = NA),
          plot.background = element_rect(fill = "#00000080", colour = NA),
          panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
          panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
          panel.grid.major.x = element_blank(),
          panel.grid.minor.x = element_blank(),
          axis.text.x = element_text(angle = 90, hjust = 1),
          plot.margin = unit(c(1, 1, 1, 1), "lines")
        )
    }
  } else {
    if (nrow(data) == 0) {
      print(paste("No after advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      ggplot(data = data, aes(ADV_STATUS, winrate, label = winrate, fill = PROTECTION_H)) + 
        geom_bar(stat = "identity", colour = "white", position = "dodge") +
        geom_text(aes(x = ADV_STATUS, y = if_else(winrate >= 0, winrate + label_shift, winrate - label_shift), label=winrate),
                  position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - (-0.4)) +
        coord_cartesian(ylim = ylim) +
        scale_fill_manual(name = "", values = c("CONV" = "#FFBD33", "Above+Below" = "#00A5CF", "Above" = "#29BF12")) + 
        facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
        labs(y = "", x = "") +
        theme_minimal() +
        theme(
          legend.position = "bottom",
          panel.border = element_rect(colour = "black", fill=NA),
          strip.background = element_rect(colour = "black", fill = NA),
          panel.background = element_rect(fill = "#00000080", colour = NA),
          plot.background = element_rect(fill = "#00000080", colour = NA),
          panel.grid.major.y = element_line(color = "darkgray", size = 0.28),
          panel.grid.minor.y = element_line(color = "darkgray", size = 0.10),
          panel.grid.major.x = element_blank(),
          panel.grid.minor.x = element_blank(),
          axis.text.x = element_text(angle = 90, hjust = 1),
          plot.margin = unit(c(1, 1, 1, 1), "lines")
        )
    }
    
  }
}


