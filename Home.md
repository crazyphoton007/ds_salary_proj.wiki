ggplot(data = df_yield_availability,
       aes(EXP_STAGE_REF_ID, PLOT_HARVESTED_PCT, label = round(PLOT_HARVESTED_PCT, 1))) + 
  geom_bar(stat = "identity", fill = "#149A40") +
  geom_text(aes(x = EXP_STAGE_REF_ID, y = PLOT_HARVESTED_PCT + 3)) +
  scale_y_continuous(breaks=seq(0, 90, 30), limits=c(0, 100)) +
  facet_wrap(~ MARKET, ncol = 3, drop = F) +
  labs(y = "",
      x = "")


ggplot(data = df_yield_availability, aes(PRODUCT_STAGE_H, winrate, label = winrate, fill = PROTECTION_H)) + 
        geom_bar(stat = "identity", colour = "white", position = "dodge") +
        geom_text(aes(x = PRODUCT_STAGE_H, y = if_else(winrate >= 0, winrate + label_shift, winrate - label_shift), label = winrate),
                  position = position_dodge(width = 1), size = 3, color = "white", vjust = label_shift - (-0.4)) +
        coord_cartesian(ylim = ylim) +
        scale_fill_manual(name = "", values = c("CONV" = "#FFBD33", "Above+Below" = "#00A5CF", "Above" = "#29BF12")) + 
        facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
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
       
