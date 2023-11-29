generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL) {
  genadvPS <- dataframe
  genadvPS <- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS[,2:4][is.na(genadvPS[,2:4])] <- " "
  
  setnames(genadvPS, old = c("Prod_RM_Group", "num_locations", "unique_comparisons", "num_comparisons"), 
           new = c("RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
  
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    # Dynamic header adjustment based on the number of columns in genadvPS
    my_header = c(title = ncol(genadvPS))
    kable_output <- kable(genadvPS, row.names = FALSE) %>%
                    kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", full_width = F, font_size = 0.5)) %>%
                    add_header_above(my_header, bold = T, background = "myblue3") %>%
                    column_spec(1, width = "5em", border_left = TRUE) %>%
                    column_spec(2, width = "4em") %>%
                    column_spec(2:3, width = "8em") %>%
                    column_spec(4, width = "8em", border_right = TRUE) %>%
                    row_spec(0, bold = T)
    print(kable_output)
  }
}
