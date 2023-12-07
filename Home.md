# Plotting the data
ggplot(data = data %>% filter(yield_advantage != 0), aes(x = STAGE, y = yield_advantage, label = round(yield_advantage, 1), fill = before_after_stage)) + 
  geom_bar(stat = "identity", position = "dodge") +
  geom_text(aes(y = if_else(yield_advantage >= 0, yield_advantage + label_shift, yield_advantage - label_shift)),
            position = position_dodge(width = 1), size = 3, color = "black") +
  coord_cartesian(ylim = ylim) +
  scale_fill_manual(name = "", values=c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
  facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free_x", space = "free_x") +
  labs(y = "", x = "") + 
  theme(legend.position = "bottom")
