> library(rmarkdown)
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
> 
> generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
+   
+   # Extract current date information
+   current_date <- Sys.Date()
+   current_year <- format(current_date, "%Y")
+   current_month <- format(current_date, "%b")
+   current_day <- format(current_date, "%d")
+   
+   # Extract week number (assuming you're looking for week00 in the example)
+   this_week <- "week00" 
+   
+   # Construct the filename based on the current date
+   expected_filename <- sprintf("TD_%s_Corn_H2H_Report_%s_%s_%s_%s.csv", 
+                                current_year, current_month, current_day, current_year, this_week)
+   
+   full_path <- file.path(folder, expected_filename)
+   
+   # Check if the file exists in the given S3 bucket path
+   list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
+   if (expected_filename %in% list_objects$Key) {
+     return(full_path)
+   } else {
+     stop(sprintf("No file found with the name %s.", expected_filename))
+   }
+ }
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
Error in generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping) : 
  No file found with the name TD_2023_Corn_H2H_Report_Sep_26_2023_week00.csv.