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
> 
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
> this_week <- "week00"
> file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
+                                             date_to_week_mapping = date_to_week_mapping)
Error in str_sub(keys_no_extension, -6, -1) : 
  could not find function "str_sub"