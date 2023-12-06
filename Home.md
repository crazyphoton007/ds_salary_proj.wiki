library(knitr)
library(kableExtra)

if (nrow(df.ordered) == 0) {
  print(paste("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", ")))
} else {
  df.ordered %>%
    kable("html", caption = "List of Products as Checks", booktabs = TRUE, align = 'c') %>%
    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "responsive"), full_width = F, position = "center") %>%
    column_spec(1, bold = TRUE, color = "blue") %>%
    column_spec(2, width = "8em") %>%
    column_spec(3, width = "8em") %>%
    column_spec(4, width = "12em") %>%
    row_spec(0, bold = TRUE, color = "white", background = "#4d79ff") %>%
    collapse_rows(columns = 1, valign = "top") %>%
    add_header_above(c(" " = 1, "Product Information" = 3))
}
