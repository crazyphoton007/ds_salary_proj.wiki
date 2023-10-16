# Install and load necessary packages
install.packages("tidyverse")
library(tidyverse)

# Read the CSV data
df <- read.csv("data.csv")

# Create a new label column to make visualization clearer
df$Label <- paste(df$MARKET, df$STAGE, df$CROP_TRAIT_TYPE_C, df$PROTECTION, sep = '-')

# Plotting using ggplot2
ggplot(df, aes(x = Label, y = win_rate)) + 
  geom_bar(stat = "identity") +
  labs(title = "Win Rate Visualization", x = "Combinations", y = "Win Rate") +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
