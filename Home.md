rm_winrate_barplot(data = df_winrate_common_checks_before_after, rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)

rm_winrate_barplot(data = df_winrate_common_checks_before_after, rm_group = c("RM090", "RM085", "RM080", "RM075", "RM070"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2)

rm_winrate_barplot(data = df_winrate_pioneer_before_after, rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"), 
           label_shift = win_y_label_shift,
           ylim = win_y_range,
           facet_ncol = 2,
           stages = c("PS3", "PS4"))