# Extract week number from date_to_week_mapping
this_week <- date_to_week_mapping %>%
  filter(date == current_date) %>%
  pull(week) # Assuming the column name in the CSV is 'week'

if (is.null(this_week) || length(this_week) == 0) {
  stop("No week mapping found for the current date.")
}
