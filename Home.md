# plot yield delta function for yield product stage & protection
rm_yield_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol) {
  data <- data %>% 
    filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))
  
  data <- data.table(data)[!is.na(yield_delta_mean)]
  data[, STAGE := as.character(STAGE)]
  data <- data %>%
    mutate(
      STAGE = factor(STAGE, levels = c("PS3", "PS4"))
    )
 
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data, aes(x = STAGE, y = yield_delta_mean, fill = CROP_TRAIT_TYPE_C, group = CROP_TRAIT_TYPE_C)) +
  # geom_bar(stat="identity", position=position_dodge(width=1), width=1, color="lightgrey") + 
  # geom_text(aes(label=sprintf("%.1f", yield_delta_mean), group=CROP_TRAIT_TYPE_C), vjust=1.5, position=position_dodge(width=1)) +
  geom_bar(stat = "identity", position = "dodge") +
  geom_text(aes(x = STAGE, y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift), label=round(yield_delta_mean, 1)),
    position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = ylim) +
  facet_grid(MARKET ~ PROTECTION) + 
  theme_minimal() + 
  #labs(title="Visualization of Yield Delta", y="Yield Delta", x="Stage") +
  scale_fill_manual(values = c("Tall"="#99FF66", "Short" = "#149A40")) + # "Tall"="green", "Short" ="="orange"
  theme(strip.background = element_rect(fill = "lightgrey", colour = "black", size = 1), 
        panel.background = element_rect(fill = "lightgrey"), 
        panel.spacing = unit(1, "lines"), 
        panel.grid.major = element_blank(),
        panel.grid.minor = element_blank() #,
        #panel.border = element_rect(colour = "black", fill=NA, size=1)
        )
  }
  
}