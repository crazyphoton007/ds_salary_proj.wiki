for (i in 0:4) {
+   print(paste("Entering loop for i:", i))
+   year <- current_year - i
+   folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
+   file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
+   name <- paste0("file_name_", ifelse(i == 0, "", paste0("previous_", ifelse(i > 1, paste0(i, "years"), ""))))
+   print(paste("constructed name for i = " , i, "is", name))
+   file_names[[name]] <- file_name
+   
+ }
[1] "Entering loop for i: 0"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"
[1] "constructed name for i =  0 is file_name_"
[1] "Entering loop for i: 1"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Sep_18_2022_week00.csv"
[1] "constructed name for i =  1 is file_name_previous_"
[1] "Entering loop for i: 2"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Sep_20_2021_week00.csv"
[1] "constructed name for i =  2 is file_name_previous_2years"
[1] "Entering loop for i: 3"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/TD_2020_Corn_H2H_Report_Sep_22_2020_week00.csv"
[1] "constructed name for i =  3 is file_name_previous_3years"
[1] "Entering loop for i: 4"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/TD_2019_Corn_H2H_Report_Sep_18_2019_week00.csv"
[1] "constructed name for i =  4 is file_name_previous_4years"
> # Accessing the file names
> current_file <- file_names$file_name
> previous_file <- file_names$file_name_previous
> previous_2years_file <- file_names$file_name_previous_2years
> previous_3years_file <- file_names$file_name_previous_3years
> previous_4years_file <- file_names$file_name_previous_4years
> # Validate current_file before using
> if(is.null(current_file)) {
+   stop("The current file is NULL. Ensure it exists in the S3 bucket.")
+ }
Error: The current file is NULL. Ensure it exists in the S3 bucket.