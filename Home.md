ggplot(data, aes(x = STAGE, y = win_rate, fill = CROP_TRAIT_TYPE_C)) +
  geom_bar(stat = "identity", position = position_dodge(width = 0.989), width = 0.7, alpha = 0.7) +
  geom_text(aes(label = ifelse(win_rate == 0, "", win_rate)),
            position = position_dodge(width = 0.989), # Match with geom_bar width
            size = 3, vjust = 1.2, color = "white", hjust = 0.5) + # Added hjust for horizontal centering
  ...
