cat(paste("No data available by product RM in", "2023,", "number of location <= 10"))

if(nrow(generate_summary_tables(df.five.years, by = "Prod_RM_Group")) == 0 & y == "2019-2023") {
  cat(paste("No data available by product RM in", "2019-2023,", "number of location <= 10"))
} else{ 