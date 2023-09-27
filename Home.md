current_year_input <- readline(prompt = "Please enter the current year: ")
Please enter the current year: 111
> if (current_year_input == "" || is.na(as.numeric(current_year_input))) {
+   stop("Please enter a valid year.")
+ } else {
+   current_year <- as.numeric(current_year_input)
+ }