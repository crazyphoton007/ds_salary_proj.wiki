library(tcltk)

# Create a dialog box for user to enter the current year
entryDialog <- tkdialog(
  title = "Enter Year",
  text = "Please enter the current year (e.g., 2023):",
  buttons = c("OK", "Cancel"),
  entry.text = format(Sys.time(), "%Y")  # Default value is the current system year
)

# Get the entered value
input_year <- tclvalue(tkentry.get(entryDialog$entry))

# Close the dialog
tkdestroy(entryDialog$win)

# Convert to numeric and validate
current_year <- as.numeric(input_year)
if(is.na(current_year) || current_year < 1900 || current_year > as.numeric(format(Sys.time(), "%Y"))) {
  stop("Invalid year entered. Please enter a valid year.")
}

# Rest of your code...
