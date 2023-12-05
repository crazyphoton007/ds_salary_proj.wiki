if (nrow(df.ordered) == 0) {
  print(paste("No product information of checks available for", paste(c("RM100", "RM105", "RM110", "RM115"), collapse = ", ")))
} else {
  kable(df.ordered, caption = "List of Products as Checks", booktabs = TRUE, align = 'c') %>%
  column_spec(1, bold = T) %>% 
  #column_spec(2, width = "2cm") %>%
  #  column_spec(4, width = "6cm") %>% 
  collapse_rows(columns = c(1, 2, 3), latex_hline = "major", valign ="top") %>%
  kable_styling(bootstrap_options = c("striped"), position = "center", latex_options = "repeat_header")
}