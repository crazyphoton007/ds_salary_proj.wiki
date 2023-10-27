region_rm_age_tables <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year = current_year, previous_year = current_year-1, three_years = paste0(current_year-3, "-", current_year), years_display = 2) 


region_rm_age_tables <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year = NULL, previous_year = NULL, three_years = NULL, years_display = 2) {
  if (is.null(current_year)) {
    current_year <- Sys.Date()$year  # or any other way you typically determine the current year
  }
  
  if (is.null(previous_year)) {
    previous_year <- current_year - 1
  }

  if (is.null(three_years)) {
    three_years <- paste0(current_year - 3, "-", current_year)
  }

  # ... rest of your function
}
