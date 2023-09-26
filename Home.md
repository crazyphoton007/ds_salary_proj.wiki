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
> 
> 
> 
> 
> 
> # Get the current year or set it manually
> current_year <- as.numeric(format(Sys.time(), "%Y"))
> # Uncomment the line below and set the year manually if needed
> # current_year <- 2024 
> 
> # Create a named list to store file names
> file_names <- list()
> 
> # Loop backward to get file names
> for (i in 0:4) {
+   year <- current_year - i
+   folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
+   file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
+   name <- paste0("file_name_", ifelse(i == 0, "", paste0("previous_", ifelse(i > 1, paste0(i, "years"), ""))))
+   file_names[[name]] <- file_name
+ }
> # Accessing the file names
> current_file <- file_names$file_name
> previous_file <- file_names$file_name_previous
> previous_2years_file <- file_names$file_name_previous_2years
> previous_3years_file <- file_names$file_name_previous_3years
> previous_4years_file <- file_names$file_name_previous_4years
> # Load data from S3 bucket
> df <- data.table(s3read_using(FUN = read.csv,
+                               bucket = "bay-breeding-np-nadit-635590664227",
+                               object = current_file,
+                               stringsAsFactors = F))
Error in UseMethod("get_objectkey") : 
  no applicable method for 'get_objectkey' applied to an object of class "NULL"
> print(current_file)
NULL
> print(previous_file)
NULL
> print(previous_2years_file)
[1] "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/TD_2021_Corn_H2H_Report_Sep_20_2021_week00.csv"
> print(previous_3years_file)
character(0)
> print(previous_4years_file)
[1] "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/TD_2019_Corn_H2H_Report_Sep_18_2019_week00.csv"