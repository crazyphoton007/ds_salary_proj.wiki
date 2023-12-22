# Check the value of 'data_input' parameter and output the corresponding text
if (params$data_input == "blue") {
  text <- paste("This report, focusing exclusively on 'Blue Data', presents the NA Short Corn",
                "P3 - P4 pipeline performance, based on the", params$year,
                "standard breeding yield trial data. NA Short Corn P3 - P4 pipeline",
                "performance report was created based on", params$year, "standard breeding",
                "yield trial data. The report provides an overview of performance on newly",
                "tested and selected germplasm against all approved performance checks",
                "(Short and Tall) by Market (RM) and product stage. ...more text...",
                sep=" ")
  wrapped_text <- strwrap(text, width=80)  # Adjust the width as needed
  cat(wrapped_text, sep="\n")
} else if (params$data_input == "blup") {
  text_blup <- paste("This report, focusing exclusively on 'Blup Data', presents the NA Short Corn",
                     "P3 - P4 pipeline performance, based on the", params$year,
                     "standard breeding yield trial data.", sep=" ")
  wrapped_text_blup <- strwrap(text_blup, width=80)  # Adjust the width as needed
  cat(wrapped_text_blup, sep="\n")
}
