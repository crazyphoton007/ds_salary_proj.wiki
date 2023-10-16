# Install and load necessary packages
install.packages("tidyverse")
library(tidyverse)

# Sample data
df <- data.frame(
  MARKET = c("RM115", "RM115", "RM115", "RM115", "RM110"),
  STAGE = c("PS3", "PS3", "PS4", "PS4", "PS4"),
  CROP_TRAIT_TYPE_C = c("Short", "Tall", "Short", "Tall", "Short"),
  win_rate = c(42.8, 33.9, 100, 30.7, 27.4)
)

# Plotting using ggplot2
ggplot(df, aes(x = interaction(MARKET, STAGE, sep = "-"), y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
  geom_bar(stat = "identity", position = "dodge") +
  labs(title = "Win Rate Visualization", x = "Market-Stage Combination", y = "Win Rate") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1)) +
  scale_fill_manual(values = c("Short" = "yellow", "Tall" = "green"))
