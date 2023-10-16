library(tidyverse)
data <- read.csv("data.csv")

p <- ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C, group = CROP_TRAIT_TYPE_C)) +
  geom_bar(stat="identity", position=position_dodge(width=0.7), width=0.3) + # Adjusted bar width to 0.3 and dodge width to 0.7
  geom_text(aes(label=sprintf("%.1f", win_rate), group=CROP_TRAIT_TYPE_C), vjust=1.5, position=position_dodge(width=0.7)) + # Adjusted dodge width for text labels
  facet_grid(MARKET ~ PROTECTION) + # Separate grids for each MARKET and PROTECTION combination
  theme_minimal() + 
  labs(title="Visualization of Win Rate", y="Win Rate", x="Stage") +
  scale_fill_manual(values = c("Tall"="yellow", "Short"="orange")) + # Changed Tall color to yellow
  theme(strip.background = element_rect(fill = "lightgrey", colour = "black", size = 1), # Changing facet label background to light grey
        panel.background = element_rect(fill = "lightgrey"), # Giving light grey background to the facets
        panel.spacing = unit(2, "lines"), # Adding gap between facets
        panel.grid.major = element_blank(),
        panel.grid.minor = element_blank(),
        panel.border = element_rect(colour = "black", fill=NA, size=1))

print(p)
