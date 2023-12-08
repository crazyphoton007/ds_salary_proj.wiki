ggplot(data = df_yield_common_checks_toppct_p3_p4, aes(MARKET, yield_delta_mean_before, label = yield_delta_mean_before, fill = PRODUCT_STAGE_H)) + 
    geom_bar(stat = "identity", colour = "white", position = "dodge") +
    geom_text(aes(x = MARKET, y = if_else(yield_delta_mean_before >= 0, yield_delta_mean_before + yield_y_label_shift, yield_delta_mean_before - yield_y_label_shift), label = yield_delta_mean_before),
              position = position_dodge(width = 1), size = 3, color = "white", vjust = yield_y_label_shift - (-0.4)) +
    coord_cartesian(ylim = yield_y_range) + 
    scale_fill_manual(name = "", values = c("PS3" = "#149A40", "PS4" = "#81CFEB")) + 
    facet_wrap(~ PRODUCT_STAGE_H, ncol = 1, drop = F) +
    labs(y = "", x = "") +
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
      axis.text.x = element_text(angle = 90, hjust = 1),
      plot.margin = unit(c(1, 1, 1, 1), "lines")
    )
