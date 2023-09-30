current_year_input <- readline(prompt = "Please enter the current year: ")

if (current_year_input == "" || 
    is.na(as.numeric(current_year_input)) || 
    as.numeric(current_year_input) < 2022 || 
    as.numeric(current_year_input) > 2028) {
  stop("Please enter a valid year between 2022 and 2028.")
} else {
  current_year <- as.numeric(current_year_input)
}

RM_table_year(df.rm.d.p, current_year, df.d.p)
RM_table_year(df.rm.previous.d.p, current_year-1, df.previous.d.p)
RM_table_year(df.rm.five.years.d.p, paste0(current_year-4, "-", current_year), df.five.years.d.p)

