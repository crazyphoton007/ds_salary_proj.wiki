for (i in 0:4) {
  year <- current_year - i
  folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
  file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
  name <- paste0("file_name_", ifelse(i == 0, "", paste0("previous_", ifelse(i > 1, paste0(i, "years"), ""))))
  
  print(paste("Assigning to:", name))  # New print statement
  file_names[[name]] <- file_name
  print(file_names)  # New print statement
}

print(current_file)
