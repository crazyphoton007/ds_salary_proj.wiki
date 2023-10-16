library(ggplot2)
library(tidyr)
library(dplyr)

# Handling duplicate entries by taking the average of win_rate for each combination of STAGE and MARKET
data <- data %>%
  group_by(STAGE, MARKET) %>%
  summarise(win_rate = mean(win_rate, na.rm = TRUE)) %>%
  ungroup()

# Reshaping the data for the heatmap
data_wider <- data %>%
  pivot_wider(names_from = MARKET, values_from = win_rate)

# Checking if the expected MARKET values are present in the data_wider dataframe
expected_markets <- c("RM115", "RM110", "R100", "R105")
missing_markets <- setdiff(expected_markets, names(data_wider))

if (length(missing_markets) > 0) {
  stop(paste("Missing MARKET values in the data:", paste(missing_markets, collapse = ", ")))
}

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
