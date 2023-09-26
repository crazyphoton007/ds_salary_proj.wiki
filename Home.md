> # Load date-to-week mapping
> date_to_week_mapping <- s3read_using(
+   read.csv,
+   bucket = "bay-breeding-np-nadit-635590664227",
+   object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
+   stringsAsFactors = F
+ )
> 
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
> # current_year <- as.numeric(format(Sys.time(), "%Y"))
> # Uncomment the line below and set the year manually if needed
> current_year <- "2023"
> 
> # Create a named list to store file names
> file_names <- list()
> # Then your loop:
> for (i in 0:4) {
+   print(paste("Entering loop for i:", i))
+   
+   year <- current_year - i
+   folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
+   file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
+   
+   if (i == 0) {
+     name <- "file_name"
+   } else if (i == 1) {
+     name <- "file_name_previous"
+   } else {
+     name <- paste0("file_name_previous_", i, "years")
+   }
+   
+   print(paste("constructed name for i =", i, "is:", name))
+   file_names[[name]] <- file_name
+ }
[1] "Entering loop for i: 0"
Error in current_year - i : non-numeric argument to binary operator