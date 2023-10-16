> data_melted <- data %>%
+   dplyr::select(MARKET, STAGE, yield_delta_mean) %>%
+   spread(key = MARKET, value = yield_delta_mean)
Error in `dplyr::select()`:
! Can't subset columns that don't exist.
✖ Column `yield_delta_mean` doesn't exist.
Run `rlang::last_error()` to see where the error occurred.



library(ggplot2)
data = read.csv("data.csv")

# Heatmap
ggplot(data, aes(STAGE, MARKET)) + 
  geom_tile(aes(fill = win_rate), color = "white") +
  geom_text(aes(label = sprintf("%.2f", win_rate)), vjust = 0.5, hjust = 0.5, color = "black", size = 3) + 
  facet_wrap(~ CROP_TRAIT_TYPE_C) +
  scale_fill_gradient(low = "white", high = "red") +
  labs(title = "Win Rate Heatmap",
       x = "Stage",
       y = "Market",
       fill = "Win Rate") +
  theme_minimal()
