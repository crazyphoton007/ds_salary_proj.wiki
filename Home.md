Quitting from lines 387-401 (dynamic_tall.Rmd) 
Error in `combine_vars()`:
! Faceting variables must have at least one value
Backtrace:
  1. rmarkdown::render(...)
  2. knitr::knit(knit_input, knit_output, envir = envir, quiet = quiet)
  3. knitr:::process_file(text, output)
  6. knitr:::process_group.block(group)
  7. knitr:::call_block(x)
     ...
 28. layout$setup(data, plot$data, plot$plot_env)
 29. ggplot2 (local) f(..., self = self)
 30. self$facet$compute_layout(data, self$facet_params)
 31. ggplot2 (local) f(...)
 34. ggplot2::combine_vars(data, params$plot_env, vars, drop = params$drop)

ggplot(data = df_winrate_common_checks_toppct_p3_p4,
       aes(MARKET, win_rate_before, label = win_rate_before, fill = PRODUCT_STAGE_H)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(x = MARKET, y = if_else(win_rate_before >= 0, win_rate_before + win_y_label_shift, win_rate_before - win_y_label_shift), label=win_rate_before),
      position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = win_y_range) + 
    scale_fill_manual(name = "",
                    values=c("PS3" = "#149A40", "PS4"= "#81CFEB")) + 
    facet_wrap(~ PRODUCT_STAGE_H, ncol = 1, drop = F) +
    labs(y = "",
       x = "") + 
    theme(
    legend.position = ("bottom")
  )