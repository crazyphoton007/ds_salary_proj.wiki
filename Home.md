render_kable <- function(data, header) {
  if (nrow(data) == 0) {
    cat("No data available by Product RM and Protection")
    return(NULL)  # Explicitly return NULL so nothing is rendered when there's no data
  } else {
    data %>%
      kable() %>%
      kable_styling(
        bootstrap_options = c("striped", "hover", "condensed", "hold_position"),
        position = "center",
        stripe_color = "gray"
      ) %>%
      add_header_above(c(header = 4), bold = TRUE, background = "myblue3") %>%
      column_spec(2:3, width = "7em") %>%
      column_spec(1, width = "7em", border_left = TRUE) %>%
      column_spec(4, width = "7em", border_right = TRUE) %>%
      row_spec(0, bold = TRUE)
  }
}


# For df2t
df2t <- subset(df2t, select = -adv)
setnames(df2t, c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
render_kable(df2t, "Above&Below")

# For df3t
df3t <- subset(df3t, select = -adv)
setnames(df3t, c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
render_kable(df3t, "Above")
