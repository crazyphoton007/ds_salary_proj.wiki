> library(svDialogs)
> result <- dlg_input("Enter the current year", Sys.Date())
> if (result$status == "OK") {
+   current_year <- as.numeric(result$response)
+ } else {
+   stop("User canceled or entered invalid input.")
+ }
Error in if (result$status == "OK") { : argument is of length zero