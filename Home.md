# Load necessary packages
library(tidyverse)

# Read the CSV data
data <- read.csv("data.csv")

# Calculate the ymin and ymax for the annotation
ymin <- min(data$win_rate) - 10
ymax <- max(data$win_rate) + 10

# Visualizing the data
p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C, group = CROP_TRAIT_TYPE_C)) +
  annotate("rect", xmin = -Inf, xmax = Inf, ymin = ymin, ymax = ymax, fill = "lightgrey", alpha = 0.5) + # Highlighting background
  geom_bar(stat="identity", position=position_dodge(width=0.8)) + # Bars for win_rate
  geom_text(aes(label=sprintf("%.1f", win_rate), group=CROP_TRAIT_TYPE_C), vjust=-0.5, position=position_dodge(width=0.8)) + # Adding text labels
  facet_grid(MARKET ~ PROTECTION, scales = "free", space = "free") + # Separate grids for each MARKET and PROTECTION combination
  theme_minimal() + 
  labs(title="Visualization of Win Rate", y="Win Rate", x="Stage") +
  scale_fill_manual(values = c("Tall"="blue", "Short"="red")) +
  theme(strip.background = element_blank(),
        strip.text = element_text(size = 10, hjust = 0.5, vjust = 0.5), # Adjusting facet label text size and position
        panel.spacing = unit(2, "lines"), # Adding gap between facets
        panel.grid.major = element_blank(),
        panel.grid.minor = element_blank(),
        panel.border = element_rect(colour = "black", fill=NA, size=1))

print(p)
