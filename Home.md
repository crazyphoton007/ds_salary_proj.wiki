ggplot(data, aes(x = STAGE, y = yield_delta_mean, fill = CROP_TRAIT_TYPE_C)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.989), width = 0.7, alpha = 0.7) +
  geom_text(aes(label = ifelse(yield_delta_mean == 0, "", as.character(round(yield_delta_mean, 1))), y = yield_delta_mean),
            position = position_dodge(width = 0.989), # Match with geom_bar width
            size = 4, vjust = 0.4, color = "white", hjust = 0.5) + # Added hjust for horizontal centering
  ...
