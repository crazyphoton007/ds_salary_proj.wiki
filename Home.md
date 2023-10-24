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