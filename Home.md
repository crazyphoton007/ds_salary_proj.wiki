current_year_input <- readline(prompt = "Please enter the current year: ")

if (current_year_input == "" || 
    is.na(as.numeric(current_year_input)) || 
    as.numeric(current_year_input) < 2022 || 
    as.numeric(current_year_input) > 2028) {
  stop("Please enter a valid year between 2022 and 2028.")
} else {
  current_year <- as.numeric(current_year_input)
}
