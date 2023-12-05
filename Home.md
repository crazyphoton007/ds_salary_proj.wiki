if (nrow(df.ordered) == 0) {
  print(paste("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", ")))
} else {
  kable(df.ordered, caption = "List of Products as Checks", booktabs = TRUE, align = 'c') %>%
    column_spec(1, bold = TRUE, border_right = TRUE, width = "3em") %>%
    column_spec(2, width = "4em") %>%
    column_spec(3, width = "5em") %>%
    column_spec(4, width = "6em") %>%
    column_spec(5, width = "4em", border_left = TRUE) %>% 
    collapse_rows(columns = 1:5, valign = "top") %>%
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center"), full_width = F, font_size = 12, position = "center", latex_options = c("hold_position", "repeat_header")) %>%
    add_header_above(header = c(" " = 5), bold = TRUE, background = "#D3D3D3")
}
