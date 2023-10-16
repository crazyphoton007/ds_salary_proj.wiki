p <- ggplot(data, aes(x = CROP_TRAIT_TYPE_C, y = win_rate, fill = STAGE, group = STAGE)) +
  geom_bar(stat="identity", position=position_dodge(width=0.8)) + # Bars for win_rate
  geom_text(aes(label=sprintf("%.1f", win_rate), group=STAGE), vjust=-0.5, position=position_dodge(width=0.8)) + # Adding text labels
  facet_grid(MARKET ~ PROTECTION, scales = "free_y") + # Separate grids for each MARKET and PROTECTION combination
  theme_minimal() + 
  labs(title="Visualization of Win Rate", y="Win Rate", x="Crop Trait Type") +
  scale_fill_manual(values = c("PS3"="green", "PS4"="orange"))

print(p)