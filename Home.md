library(ggplot2)
library(dplyr)

# Reading the CSV data
data <- read.csv(textConnection("
MARKET,STAGE,CROP_TRAIT_TYPE_C,PROTECTION,win_rate
RM100,PS3,Tall,Above,51.5
RM100,PS4,Tall,Above,70.5
RM105,PS4,Short,Above,45.6
...
RM115,PS4,Short,Above,100"), header = TRUE, sep = ",")

# Visualizing the data
p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C, group = CROP_TRAIT_TYPE_C)) +
  geom_bar(stat="identity", position=position_dodge(width=0.8)) + # Bars for win_rate
  geom_text(aes(label=sprintf("%.1f", win_rate), group=CROP_TRAIT_TYPE_C), vjust=-0.5, position=position_dodge(width=0.8)) + # Adding text labels
  facet_grid(MARKET ~ PROTECTION) + # Separate grids for each MARKET and PROTECTION combination
  theme_minimal() + 
  labs(title="Visualization of Win Rate", y="Win Rate", x="Stage") +
  scale_fill_manual(values = c("Tall"="blue", "Short"="red"))

print(p)
