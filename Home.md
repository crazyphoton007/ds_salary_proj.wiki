rm_yield_protection_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, before_advancement = TRUE) {
  data <- data %>% 
  filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group)) 
  
  if (before_advancement) {
    if (nrow(data) == 0) {
      print(paste("No before advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      ggplot(data = data,
             aes(PRODUCT_STAGE_H, yield_delta_mean, label = round(yield_delta_mean, 1), fill = PROTECTION_H)) + 
        geom_bar(stat = "identity", position = "dodge") +
        geom_text(aes(x = PRODUCT_STAGE_H, y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)),
                  position = position_dodge(width = 1), size = 3, color = "black") +
        coord_cartesian(ylim = ylim) +
        scale_fill_manual(name = "",
                          values=c("Tall" = "#29BF12", "Short" = "#00A5CF")) +  # Adjust color codes as needed
        facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
        labs(y = "",
             x = "") + 
        theme_minimal() +
        theme(
          strip.background = element_rect(fill = "white", colour = "black", size = 1),
          strip.text = element_text(size = 16, face = "bold"),
          panel.background = element_rect(fill = "white"),
          panel.spacing = unit(1, "lines"),
          panel.grid.major = element_blank(),
          panel.grid.minor = element_blank(),
          panel.border = element_rect(colour = "black", fill = NA, size = 1),
          axis.text.x = element_text(angle = 45, hjust = 1),
          legend.position = "bottom"
        )
    }
  } else {
    if (nrow(data) == 0) {
      print(paste("No after advancement data available for", paste(rm_group, collapse = ", ")))
    } else {
      ggplot(data = data,
             aes(ADV_STATUS, yield_delta_mean, label = round(yield_delta_mean, 1), fill = PROTECTION_H)) + 
        geom_bar(stat = "identity", position = "dodge") +
        geom_text(aes(x = ADV_STATUS, y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)),
                  position = position_dodge(width = 1), size = 3, color = "black") +
        coord_cartesian(ylim = ylim) +
        scale_fill_manual(name = "",
                          values=c("Tall" = "#29BF12", "Short" = "#00A5CF")) +  # Adjust color codes as needed
        facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
        labs(y = "",
             x = "") + 
        theme_minimal() +
        theme(
          strip.background = element_rect(fill = "white", colour = "black", size = 1),
          strip.text = element_text(size = 16, face = "bold"),
          panel.background = element_rect(fill = "white"),
          panel.spacing = unit(1, "lines"),
          panel.grid.major = element_blank(),
          panel.grid.minor = element_blank(),
          panel.border = element_rect(colour = "black", fill = NA, size = 1),
          axis.text.x = element_text(angle = 45, hjust = 1),
          legend.position = "bottom"
        )
    }
  }
}
