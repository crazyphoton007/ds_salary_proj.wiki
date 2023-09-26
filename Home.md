# Prepare the environment for rendering the Rmd
env <- new.env()
env$df <- df
env$df.d.p <- df.d.p
env$file_name <- current_file
env$file_name_previous <- previous_file
env$file_name_previous_2years <- previous_2years_file
env$file_name_previous_3years <- previous_3years_file
env$file_name_previous_4years <- previous_4years_file
