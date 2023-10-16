library(ggplot2)
data = read.csv("data.csv")

# Heatmap
ggplot(data, aes(STAGE, MARKET)) + 
  geom_tile(aes(fill = win_rate), color = "white") +
  facet_wrap(~ CROP_TRAIT_TYPE_C) +
  scale_fill_gradient(low = "white", high = "red") +
  labs(title = "Win Rate Heatmap",
       x = "Stage",
       y = "Market",
       fill = "Win Rate") +
  theme_minimal()
