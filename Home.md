# Load the ggplot2 library
library(ggplot2)

# Continue with the dataframe 'df' as created in the previous step

# Define the colors for the categories
category_colors <- c("PS4" = "blue", "PS3" = "darkgrey", "PS2.5" = "lightblue")

# Create the bar plot
p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.75)) +
  scale_fill_manual(values = category_colors) +
  facet_wrap(~Year, scales = 'free_x') +
  labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks",
       x = "",
       y = "Yield (YLD_BE [bu/ac])",
       fill = "Category") +
  theme_minimal() +
  theme(legend.position = "bottom") +
  theme(axis.text.x = element_text(angle = 0, hjust = 0.5, vjust = 0.5))

# Annotate each RM group with "2026 to 2028"
rm_labels <- data.frame(label = rep("2026 to 2028", 6), RM = levels(df$RM))

p + geom_text(data = rm_labels, aes(x = RM, y = -Inf, label = label), 
              vjust = -1.5, angle = 0, color = "black", size = 3.5)
