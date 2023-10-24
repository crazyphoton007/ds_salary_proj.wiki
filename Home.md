generate_breeding_locations_by_productRM_table <- function(dataframe, title = NULL, country) {
  
  genadvPS <- dataframe
  genadvPS <- genadvPS[order(genadvPS$Prod_RM_Group),]
  genadvPS <- genadvPS[,c(-2)]
  genadvPS[,2:4][is.na(genadvPS[,2:4])] <- " "
  
  # Adjust column names based on country
  if (country == "USA") {
    setnames(genadvPS, c("RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
  } else if (country == "Canada") {
    setnames(genadvPS, c("Product RM Group", "Locations", "Unique Comparisons", "Individual Comparisons"))
  }
  
  if (nrow(genadvPS) == 0) {
    cat("No data available by Product RM")
  } else {
    my_header = c(4)
    names(my_header) = c(title)
    
    kable(genadvPS, row.names = FALSE) %>% 
      kable_styling(bootstrap_options = c("striped", "hover", "condensed", "center", full_width = F, font_size = 0.5)) %>% 
      add_header_above(my_header, bold = T, background = "myblue3") 
  }
}
