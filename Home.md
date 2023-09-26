for (i in 0:4) {
+   year <- current_year - i
+   folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
+   file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
+   name <- paste0("file_name_", ifelse(i == 0, "", paste0("previous_", ifelse(i > 1, paste0(i, "years"), ""))))
+   file_names[[name]] <- file_name
+ }
> print(matched_files) # Adding this line to print and verify matched files
Error in print(matched_files) : object 'matched_files' not found
> matched_files <- grep(this_week, list_objects$Key, value = TRUE)
Error in is.factor(x) : object 'list_objects' not found
> print(matched_files) # Adding this line to print and verify matched files
Error in print(matched_files) : object 'matched_files' not found
> print(folder_path)
[1] "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/"