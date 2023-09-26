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
+   # this_week <- date_to_week_mapping %>% 
+   #   filter(
+   #     date == format(Sys.time(), "%Y-%m-%d"))
+   
+   # Set this_week for testing
+   this_week <- "week00"
+   
+   list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
+   
+   keys <- list_objects$Key
+   
+   keys_no_extension <- tools::file_path_sans_ext(keys)
+   
+   key <- keys[str_sub(keys_no_extension, -6, -1) == this_week]
+   
+   if (is.null(key) || length(key) == 0) {
+     stop("No file found for the specified week.")
+   } else if (length(key) > 1) {
+     stop("multiple week data available")
+   }
+   
+   return(key)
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
> # Accessing the file names
> current_file <- file_names$file_name
> previous_file <- file_names$file_name_previous
> previous_2years_file <- file_names$file_name_previous_2years
> previous_3years_file <- file_names$file_name_previous_3years
> previous_4years_file <- file_names$file_name_previous_4years
> 
> # Load data from S3 bucket
> df <- data.table(s3read_using(FUN = read.csv,
+                               bucket = "bay-breeding-np-nadit-635590664227",
+                               object = current_file,
+                               stringsAsFactors = F))
Error in UseMethod("get_objectkey") : 
  no applicable method for 'get_objectkey' applied to an object of class "NULL"