```{r}
generate_table <- function(df, header_text) {
  if (nrow(df) == 0) {
    cat("No data available by Product RM and Protection")
  } else {
    df %>%
      kable() %>%
      kable_styling(
        bootstrap_options = c("striped", "hover", "condensed", "hold_position"),
        position = "center",
        stripe_color = "gray"
      ) %>%
      add_header_above(setNames(list(4), header_text), bold = TRUE, background = "myblue3") %>%
      column_spec(2:3, width = "7em") %>%
      column_spec(1, width = "7em", border_left = TRUE) %>%
      column_spec(4, width = "7em", border_right = TRUE) %>%
      row_spec(0, bold = TRUE)
  }
}


```

```{r}

generate_table_repeat_header <- function(df) {
  if (nrow(df) == 0) {
  cat("No data available by Product RM")
} else {
  kable(df, longtable = TRUE) %>%
    column_spec(2, width = "4em") %>%
    column_spec(1, width = "7em", border_left = TRUE) %>%
    column_spec(3, width = "7.5em") %>%
    column_spec(4, width = "7em", border_right = TRUE) %>%
    row_spec(0, bold = TRUE, color = 'blue') %>%
    kable_styling(
      bootstrap_options = c("striped", "hover", "condensed", "hold_position"),
      position = "center",
      stripe_color = "gray"
    ) %>%
    kable_styling(latex_options = "repeat_header")
}
}


```

```{r}
breeding_rm_ps_plot <- function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift) {
  ggplot(dataframe, aes(y = adv, x = Prod_RM_Group, fill = Product_Stage_H)) + 
    geom_bar(stat = "identity", position = position_dodge(preserve = "single"), width = 0.8, color = "gray") + 
    coord_cartesian(ylim = c(ymin, ymax)) + 
    geom_text(
      aes(
        x = Prod_RM_Group,
        y = if_else(adv > 0, adv + shift, adv - shift),
        label = round(adv, 1)
      ),
      position = position_dodge(width = 0.8),
      size = 3,
      color = "black",
      hjust = 0.3
    ) +
    scale_fill_manual(
      name = "",
      labels = c("PR" = "Product", "ND" = "New Deploy"),
      values = c("PR" = "#009900", "ND" = "#99FF66")
    ) +
    ylab("YLD Delta") +
    geom_hline(yintercept = 0, size = 0.2) +
    theme_bw() +
    theme(
      strip.text = element_text(size = 4, face = "bold", color = "blue3", hjust = 0),
      legend.title = element_text(size = 10),
      legend.text = element_text(size = 10),
      legend.key.size = unit(1, 'lines'),
      legend.position = "bottom",
      axis.title.x = element_blank(),
      axis.text.x = element_text(angle = 0, size = 10, face = "bold"),
      plot.title = element_text(size = 18, face = "bold", color = "black", hjust = 0.5),
      plot.margin = unit(c(1, 1, 1, 1), "cm"),
      panel.spacing = unit(c(0.5, 0.5, 0.5, 0.5), "cm"),
      plot.background = element_rect(colour = "black", size = 0.5),
      axis.text.y = element_text(size = 10, face = "bold"),
      axis.title.y = element_text(size = 10, face = "bold"),
      panel.grid.major.x = element_blank(),
      axis.text = element_text(size = 23, face = "bold"),
      panel.grid = element_line(colour = "gray", linetype = 2, size = 0.05)
    )
}

```