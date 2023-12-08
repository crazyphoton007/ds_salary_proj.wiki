ggplot(data = df_winrate_common_checks_toppct_p3_p4,
       aes(MARKET, win_rate_before, label = win_rate_before, fill = PRODUCT_STAGE_H)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(x = MARKET, y = if_else(win_rate_before >= 0, win_rate_before + win_y_label_shift, win_rate_before - win_y_label_shift), label=win_rate_before),
      position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = win_y_range) + 
    scale_fill_manual(name = "",
                    values=c("PS3" = "#149A40", "PS4"= "#81CFEB")) + 
    facet_wrap(~ PRODUCT_STAGE_H, ncol = 1, drop = F) +
    labs(y = "",
       x = "") + 
    theme(
    legend.position = ("bottom")
  )