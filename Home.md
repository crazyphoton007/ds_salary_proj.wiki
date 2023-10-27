if (is.null(current_year)) {
    current_year <- Sys.Date()$year  # or any other way you typically determine the current year
  }
  
  if (is.null(previous_year)) {
    previous_year <- current_year - 1
  }

  if (is.null(three_years)) {
    three_years <- paste0(current_year - 3, "-", current_year)
  }