ggplot(data = df_yield_common_checks_toppct_p3_p4,
       aes(MARKET, yield_delta_mean_before, label = yield_delta_mean_before, fill = PRODUCT_STAGE_H)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(x = MARKET, y = if_else(yield_delta_mean_before >= 0, yield_delta_mean_before + yield_y_label_shift, yield_delta_mean_before - yield_y_label_shift), label=yield_delta_mean_before),
      position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = yield_y_range) + 
    scale_fill_manual(name = "",
                    values=c("PS3" = "#149A40", "PS4"= "#81CFEB")) + 
    facet_wrap(~ PRODUCT_STAGE_H, ncol = 1, drop = F) +
    labs(y = "",
       x = "") + 
    theme(
    legend.position = ("bottom")
  )