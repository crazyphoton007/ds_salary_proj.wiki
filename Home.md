# Install and load necessary packages
install.packages("tidyverse")
library(tidyverse)

# Sample data from your CSV
df <- read.csv(text = "
MARKET,STAGE,CROP_TRAIT_TYPE_C,PROTECTION,win_rate
RM100,PS3,Tall,Above,51.5
RM100,PS4,Tall,Above,70.5
RM105,PS4,Short,Above,45.6
RM105,PS4,Tall,Above,23
RM105,PS3,Short,Above,43.8
RM105,PS3,Short,Above+Below,50.8
RM105,PS3,Tall,Above+Below,42.9
RM105,PS4,Short,Above+Below,68.6
RM105,PS4,Tall,Above+Below,58.9
RM110,PS3,Short,Above,45.8
RM110,PS3,Tall,Above,30.3
RM110,PS3,Tall,Above+Below,34
RM110,PS4,Short,Above+Below,35.2
RM110,PS4,Tall,Above,33.4
RM110,PS4,Short,Above,27.4
RM115,PS3,Short,Above,42.8
RM115,PS3,Tall,Above+Below,33.9
RM115,PS4,Tall,Above,30.7
RM115,PS4,Tall,Above+Below,39.9
RM115,PS4,Short,Above,100")

# Spread the data to have separate columns for 'Short' and 'Tall' values
df_spread <- df %>% 
  spread(CROP_TRAIT_TYPE_C, win_rate) %>%
  group_by(MARKET, STAGE) %>%
  summarise(Short = sum(Short, na.rm = TRUE), Tall = sum(Tall, na.rm = TRUE)) %>%
  ungroup()

# Plotting using ggplot2
ggplot(df_spread, aes(x = interaction(MARKET, STAGE, sep = "-"))) + 
  geom_bar(aes(y = Short, fill = "Short"), stat = "identity", position = "stack") +
  geom_bar(aes(y = Tall, fill = "Tall"), stat = "identity", position = "stack") +
  labs(title = "Win Rate Visualization", x = "Market-Stage Combination", y = "Win Rate") +
  scale_fill_manual(values = c("Short" = "yellow", "Tall" = "green")) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
