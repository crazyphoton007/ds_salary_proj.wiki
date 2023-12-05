geom_bar(stat = "identity", position = position_dodge(width = 0.8), width = 0.7) +
geom_text(aes(x = STAGE, 
              y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift), 
              label = win_rate),
          position = position_dodge(width = 0.8), size = 3, color = "black") +
