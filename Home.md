rm_winrate_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = T) {
  data <- data %>% 
  filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) %>% 
    mutate(winrate = round(winrate*100,1))
  if (before_advancement) {
    if (nrow(data) == 0) {
    print(paste("No before advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      ggplot(data = data,
       aes(PRODUCT_STAGE_H, winrate, label = winrate, fill = PROTECTION_H)) + 
  geom_bar(stat = "identity", position = "dodge") +
  geom_text(aes(x = PRODUCT_STAGE_H, y = if_else(winrate >= 0, winrate + label_shift, winrate - label_shift), label=winrate),
      position = position_dodge(width = 1), size = 3, color = "black") +
  coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "",
                  #  values=c("CONV" = "#FF8C00", "Above/Below" = "#6495ED", "Above" = "#A0522D")) + 
                   values=c("CONV" = "#FFBD33", "Above+Below" = "#33FF57", "Above" = "#DBFF33")) + 
  facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
  labs(y = "",
       x = "") + 
  theme(
    legend.position = ("bottom")
  )
    }
      
  } else {
    if (nrow(data) == 0) {
    print(paste("No after advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      ggplot(data = data,
       aes(ADV_STATUS, winrate, label = winrate, fill = PROTECTION_H)) + 
  geom_bar(stat = "identity", position = "dodge") +
  geom_text(aes(x = ADV_STATUS, y = if_else(winrate >= 0, winrate + label_shift, winrate - label_shift), label=winrate),
      position = position_dodge(width = 1), size = 3, color = "black") +
  coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "",
                 #   values=c("CONV" = "#FF8C00", "Above/Below" = "#6495ED", "Above" = "#A0522D")) + 
         values=c("CONV" = "#FFBD33", "Above+Below" = "#33DBFF", "Above" = "#BD33FF")) + 
  facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
  labs(y = "",
       x = "") + 
  theme(
    legend.position = ("bottom")
  )
    }
      
  }
 
}