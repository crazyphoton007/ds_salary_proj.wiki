generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
   
   this_week <- "week00" 

   # List all files in the specified S3 bucket path
   list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
   
   # Filter out file names containing this_week for the specified year
   matched_files <- grep(this_week, list_objects$Key, value = TRUE)
   
   if (length(matched_files) == 0) {
     stop(sprintf("No file found with the tag %s in the folder %s.", this_week, folder))
   } else if (length(matched_files) > 1) {
     stop("Multiple files with the specified week tag found.")
   }

   return(matched_files[1])
}
