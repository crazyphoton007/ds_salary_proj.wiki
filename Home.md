generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
   
   # Extract current date information
   current_date <- Sys.Date()
   current_year <- format(current_date, "%Y")
   current_month <- format(current_date, "%b")
   current_day <- format(current_date, "%d")
   
   # Extract week number (assuming you're looking for week00 in the example)
   this_week <- "week00" 
   
   # Construct the filename based on the current date
   expected_filename <- sprintf("TD_%s_Corn_H2H_Report_%s_%s_%s_%s.csv", 
                                current_year, current_month, current_day, current_year, this_week)
   
   full_path <- file.path(folder, expected_filename)
   
   # Check if the file exists in the given S3 bucket path
   list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
   if (expected_filename %in% list_objects$Key) {
      return(full_path)
   } else {
      stop(sprintf("No file found with the name %s.", expected_filename))
   }
}
