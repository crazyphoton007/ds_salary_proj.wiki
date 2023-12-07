# ... [previous code remains the same]

# Plotting the data with adjustments to geom_text
ggplot(data, aes(x = STAGE, y = yield_advantage, fill = before_after_stage)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.70), width = 0.7) +
  geom_text(aes(label = ifelse(yield_advantage == 0, "", round(yield_advantage, 1))),
            position = position_dodge(width = 0.75), size = 3, vjust = label_shift, check_overlap = TRUE) +
  coord_cartesian(ylim = ylim) +
  facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
  scale_fill_manual(values = c("Tall" = "#29BF12", "Short" = "#00A5CF")) +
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

# ... [rest of the function]
