```{r results='asis', echo=FALSE, warning=FALSE, message=FALSE}
library(knitr)
library(kableExtra)

# Assuming df.ordered is your dataframe
# Replace this with your actual dataframe
# df.ordered <- data.frame(...) 

if (nrow(df.ordered) == 0) {
  cat("No product information of checks available for RM100, RM105, RM110, RM115")
} else {
  df.ordered %>%
    kable(
      "latex", 
      booktabs = TRUE,
      caption = "List of Products as Checks",
      align = 'c'
    ) %>%
    kable_styling(
      full_width = FALSE, 
      position = "center"
    ) %>%
    add_header_above(c(" " = 1, "Group A" = 2, "Group B" = 1), bold = TRUE) %>%
    column_spec(1, bold = TRUE, border_right = TRUE) %>%
    row_spec(0, extra_latex_after = "\\hline") %>%  # Add top border
    row_spec(nrow(df.ordered), extra_latex_after = "\\hline")  # Add bottom border
}
