generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL, country) {
  
  genadvPS <- dataframe
  genadvPS <- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS[,2:4][is.na(genadvPS[,2:4])] <- " "
  
  country <- tolower(country)
  
  if (country == "usa") {
    setnames(genadvPS, c("RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
  } else if (country == "can") {
    setnames(genadvPS, c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
  } else {
    stop("Invalid country specified.")
  }
  
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    if (country == "usa") {
      kable(genadvPS, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", full_width = F, font_size = 0.5)) %>%
      add_header_above(my_header, bold = T, background = "myblue3") %>%
      column_spec(1, width = "5em", border_left = TRUE) %>% 
      column_spec(2, width = "4em") %>%
      column_spec(2:3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>% 
      row_spec(0, bold = T)
    } else if (country == "can") {
      kable(genadvPS, row.names = FALSE) %>%
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", full_width = F, font_size = 0.5)) %>%
      add_header_above(my_header, bold = T, background = "myblue3") %>%
      column_spec(1, width = "8em", border_left = TRUE) %>%
      column_spec(2:3, width = "8em") %>%
      column_spec(4, width = "8em", border_right = TRUE) %>% 
      row_spec(0, bold = T)
    }
  }
}

******************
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
