> for (i in 0:4) {
+   year <- current_year - i
+   folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
+   print(folder_path) # Print the folder path for each iteration
+   file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
+   name <- paste0("file_name_", ifelse(i == 0, "", paste0("previous_", ifelse(i > 1, paste0(i, "years"), ""))))
+   file_names[[name]] <- file_name
+ }
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Sep_18_2022_week00.csv"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Sep_20_2021_week00.csv"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/TD_2020_Corn_H2H_Report_Sep_22_2020_week00.csv"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/"
[1] "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/TD_2019_Corn_H2H_Report_Sep_18_2019_week00.csv"