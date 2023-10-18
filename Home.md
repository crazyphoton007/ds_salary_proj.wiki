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
