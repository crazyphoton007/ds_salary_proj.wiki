
ggplot(data, aes(STAGE, win_rate, fill = CROP_TRAIT_TYPE_C)) +
  geom_boxplot() +
  facet_wrap(~ MARKET) +
  labs(title = "Distribution of Win Rate across Stages",
       x = "Stage",
       y = "Win Rate") +
  theme_minimal()

