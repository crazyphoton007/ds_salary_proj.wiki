library(ggplot2)
library(tidyr)
library(dplyr)

# Assuming 'data' is loaded from the CSV you've provided

# Reshaping the data for the heatmap
data_wider <- data %>%
  dplyr::select(MARKET, STAGE, win_rate) %>%
  pivot_wider(names_from = MARKET, values_from = win_rate)

# Plotting the heatmap
p <- ggplot(data_wider, aes(x = reorder(STAGE, -as.numeric(STAGE)))) +
  geom_tile(aes(y = RM115, fill = RM115), width = 0.95, height = 0.5) +
  geom_tile(aes(y = RM110, fill = RM110), width = 0.95, height = 0.5) +
  geom_tile(aes(y = R100, fill = R100), width = 0.95, height = 0.5) +
  geom_tile(aes(y = R105, fill = R105), width = 0.95, height = 0.5) +
  scale_fill_gradient(low = "yellow", high = "green") +
  theme_minimal() +
  labs(x = NULL, y = NULL) +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),
    panel.grid.major = element_blank(),
    panel.grid.minor = element_blank(),
    panel.border = element_blank(),
    panel.background = element_blank()
  ) +
  scale_y_continuous(breaks = NULL)

print(p)
