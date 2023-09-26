# Prompt the user to input the current year
input_year <- readline(prompt = "Please enter the current year (e.g., 2023): ")

# Convert the entered value to a numeric type
current_year <- as.numeric(input_year)

# Validate the input to ensure it's a valid year (e.g., between 1900 and the current system year)
if(is.na(current_year) || current_year < 1900 || current_year > as.numeric(format(Sys.time(), "%Y"))) {
  stop("Invalid year entered. Please enter a valid year.")
}

# Rest of your code...
