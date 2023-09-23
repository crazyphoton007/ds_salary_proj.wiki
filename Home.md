> library(rmarkdown)
> library(ggpubr)
> library(aws.s3)
> library(tidyverse)
> library(data.table)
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
> # Set this_week for testing
> this_week <- "week99"
> generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
+   list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
+   keys <- list_objects$Key
+   keys_no_extension <- tools::file_path_sans_ext(keys)
+  key <- keys[str_sub(keys_no_extension, -6, -1) == this_week] 
+   if(length(key) == 1) {
+     return(key)
+   } else if (length(key) > 1) {
+     stop("multiple week data available")
+   }
+   return(key)
+ }
> file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
+                                             date_to_week_mapping = date_to_week_mapping)
> df <- data.table(s3read_using(FUN = read.csv,
+                               bucket = "bay-breeding-np-nadit-635590664227",
+                               object = file_name,
+                               stringsAsFactors = F))
Error in if (grepl("^s3://", x)) { : argument is of length zero