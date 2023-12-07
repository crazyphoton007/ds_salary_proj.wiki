```{r common_rm120_95_yield_before_after_plot, fig.width=7, fig.height=9.5}
rm_yield_barplot(data = df_yield_common_checks_before_after, rm_group = c("RM120", "RM115", "RM110", "RM105", "RM100", "RM095"), 
           label_shift = yield_y_label_shift,
           ylim = yield_y_range,
           facet_ncol = 2)
```


```{r self_defined_function}
rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  data <- data %>% 
  filter(MARKET %in% rm_group) %>% 
    mutate(MARKET = factor(MARKET, levels = rm_group))
  
  data <- data.table(data)[!is.na(yield_advantage)]
  data[, STAGE := ifelse(is.na(STAGE), 'ND2024', as.character(STAGE))]
  data <- data %>%
     mutate(
    STAGE = factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", "ND2024"))
  )
  
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
  } else {
    ggplot(data = data,
       aes(STAGE, yield_advantage, label = round(yield_advantage, 1), fill = before_after_stage)) + 
    geom_bar(stat = "identity", position = "dodge") +
    geom_text(aes(x = STAGE, y = if_else(yield_advantage >= 0, yield_advantage + label_shift, yield_advantage - label_shift)),
      position = position_dodge(width = 1), size = 3, color = "black") +
    coord_cartesian(ylim = ylim) +
    scale_fill_manual(name = "",
                    values=c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE"= "#81CFEB")) + 
    facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
    labs(y = "",
       x = "") + 
    theme(
    legend.position = ("bottom")
  )
  }
  
}

```