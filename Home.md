current_year_input <- readline(prompt = "Please enter the current year: ")
current_year <- as.numeric(current_year_input)

if (is.na(current_year)) {
  stop("Please enter a valid year.")
}
