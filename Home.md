library(ggplot2)

# Sample data based on the provided image
data <- data.frame(
  MARKET = c("RM115", "RM115", "RM115", "RM110"),
  STAGE = c("PS3", "PS4", "PS4", "PS4"),
  win_rate = c(33.9, 30.7, 39.9, 100),
  CROP_TRAIT_TYPE_C = c("Tall", "Tall", "Tall", "Short")
)

# Plot
ggplot(data, aes(MARKET, STAGE)) + 
  geom_tile(aes(fill = win_rate), color = "white") +
  geom_text(aes(label = win_rate), size = 5, color = "black") +
  scale_fill_gradient(low = "yellow", high = "green") +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 90, hjust = 1, vjust = 0.5),
        axis.title = element_blank()) +
  labs(fill = "Win Rate") +
  geom_text(data = unique(data[c("CROP_TRAIT_TYPE_C")]), 
            aes(x = Inf, y = STAGE, label = CROP_TRAIT_TYPE_C),
            hjust = 0, size = 5, inherit.aes = FALSE)
