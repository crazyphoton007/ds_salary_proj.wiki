for (i in 0:4) {
  print(paste("Entering loop for i:", i))
  
  year <- current_year - i
  folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
  file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
  
  if (i == 0) {
    name <- "file_name"
  } else if (i == 1) {
    name <- "file_name_previous"
  } else {
    name <- paste0("file_name_previous_", i, "years")
  }
  
  print(paste("constructed name for i =", i, "is:", name))
  file_names[[name]] <- file_name
}
