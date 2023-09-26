library(rmarkdown)
> library(ggpubr)
> library(aws.s3)
> library(tidyverse)
> library(data.table)
> 
> Sys.setenv(TZ = "America/Chicago")
> 
> # Load date-to-week mapping
> date_to_week_mapping <- s3read_using(
+   read.csv,
+   bucket = "bay-breeding-np-nadit-635590664227",
+   object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
+   stringsAsFactors = F
+ )
> generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
+   
+   this_week <- "week00" 
+   
+   # List all files in the specified S3 bucket path
+   list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
+   
+   # Filter out file names containing this_week for the specified year
+   matched_files <- grep(this_week, list_objects$Key, value = TRUE)
+   
+   print(matched_files) # Adding this line to print and verify matched files
+   
+   if (length(matched_files) == 0) {
+     stop(sprintf("No file found with the tag %s in the folder %s.", this_week, folder))
+   } 
+   
+   # If there are multiple files with the tag, fetch the latest based on LastModified
+   if (length(matched_files) > 1) {
+     last_modified_dates <- list_objects$LastModified[match(matched_files, list_objects$Key)]
+     latest_file <- matched_files[which.max(as.POSIXct(last_modified_dates, format="%Y-%m-%d %H:%M:%S"))]
+     return(latest_file)
+   }
+   
+   return(matched_files[1])
+ }
> # Get the current year or set it manually
> current_year <- as.numeric(format(Sys.time(), "%Y"))
> # Uncomment the line below and set the year manually if needed
> # current_year <- 2024 
> 
> # Create a named list to store file names
> file_names <- list()
> # Then your loop:
> for (i in 0:4) {
+   year <- current_year - i
+   folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
+   file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
+   name <- paste0("file_name_", ifelse(i == 0, "", paste0("previous_", ifelse(i > 1, paste0(i, "years"), ""))))
+   
+   print(paste("Assigning to:", name))
+   file_names[[name]] <- file_name
+   print(file_names)
+   cat("Checking year:", year, "\n")
+   cat("Folder path:", folder_path, "\n")
+ }
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"
[1] "Assigning to: file_name_"
$file_name_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"

Checking year: 2023 
Folder path: projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/ 
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Sep_18_2022_week00.csv"
[1] "Assigning to: file_name_previous_"
$file_name_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"

$file_name_previous_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Sep_18_2022_week00.csv"

Checking year: 2022 
Folder path: projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/ 
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Sep_20_2021_week00.csv"
[1] "Assigning to: file_name_previous_2years"
$file_name_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"

$file_name_previous_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Sep_18_2022_week00.csv"

$file_name_previous_2years
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Sep_20_2021_week00.csv"

Checking year: 2021 
Folder path: projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/ 
[1] "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/TD_2020_Corn_H2H_Report_Sep_22_2020_week00.csv"
[1] "Assigning to: file_name_previous_3years"
$file_name_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"

$file_name_previous_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Sep_18_2022_week00.csv"

$file_name_previous_2years
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Sep_20_2021_week00.csv"

$file_name_previous_3years
[1] "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/TD_2020_Corn_H2H_Report_Sep_22_2020_week00.csv"

Checking year: 2020 
Folder path: projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/ 
[1] "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/TD_2019_Corn_H2H_Report_Sep_18_2019_week00.csv"
[1] "Assigning to: file_name_previous_4years"
$file_name_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/TD_2023_Corn_H2H_Report_Sep_18_2023_week00.csv"

$file_name_previous_
[1] "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/TD_2022_Corn_H2H_Report_Sep_18_2022_week00.csv"

$file_name_previous_2years
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Sep_20_2021_week00.csv"

$file_name_previous_3years
[1] "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/TD_2020_Corn_H2H_Report_Sep_22_2020_week00.csv"

$file_name_previous_4years
[1] "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/TD_2019_Corn_H2H_Report_Sep_18_2019_week00.csv"

Checking year: 2019 
Folder path: projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/ 
> # Accessing the file names
> current_file <- file_names$file_name
> previous_file <- file_names$file_name_previous
> previous_2years_file <- file_names$file_name_previous_2years
> previous_3years_file <- file_names$file_name_previous_3years
> previous_4years_file <- file_names$file_name_previous_4years
> 
> # Validate current_file before using
> if(is.null(current_file)) {
+   stop("The current file is NULL. Ensure it exists in the S3 bucket.")
+ }
Error: The current file is NULL. Ensure it exists in the S3 bucket.