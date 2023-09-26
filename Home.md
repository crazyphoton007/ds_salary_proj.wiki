# ... [rest of your code before the filename generation]

generate_filenames_for_year <- function(current_year, date_to_week_mapping) {
  
  base_folder <- "projects/nabd/commercial_report/corn/"
  
  filenames <- list()
  
  # Loop from the current year to five years before
  for (i in 0:5) {
    year <- as.integer(current_year) - i
    folder_name <- paste(base_folder, "corn_H2H_", year, "_weeklydata/", sep="")
    filenames[[i + 1]] <- generate_current_week_filename(folder = folder_name,
                                                         date_to_week_mapping = date_to_week_mapping)
  }
  
  return(filenames)
}

# current_year <- format(Sys.time(), "%Y")
current_year <- "2023"
filenames_list <- generate_filenames_for_year(current_year, date_to_week_mapping)

file_name <- filenames_list[[1]]
file_name_previous <- filenames_list[[2]]
file_name_previous_previous <- filenames_list[[3]]
file_name_previous_4years <- filenames_list[[4]]
file_name_previous_5years <- filenames_list[[5]]

# ... [rest of your code after the filename generation]
