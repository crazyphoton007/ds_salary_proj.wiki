generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
   
   this_week <- "week00" 
   
   # List all files in the specified S3 bucket path
   list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
   
   # Filter out file names containing this_week for the specified year
   matched_files <- grep(this_week, list_objects$Key, value = TRUE)
   
   print(matched_files) # Adding this line to print and verify matched files
   
   if (length(matched_files) == 0) {
     stop(sprintf("No file found with the tag %s in the folder %s.", this_week, folder))
   } 
   
   # If there are multiple files with the tag, fetch the latest based on LastModified
   if (length(matched_files) > 1) {
     last_modified_dates <- list_objects$LastModified[match(matched_files, list_objects$Key)]
     latest_file <- matched_files[which.max(as.POSIXct(last_modified_dates, format="%Y-%m-%d %H:%M:%S"))]
     return(latest_file)
   }
   
   return(matched_files[1])
 }
