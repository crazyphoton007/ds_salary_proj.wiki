generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
   list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
   keys <- list_objects$Key
   keys_no_extension <- tools::file_path_sans_ext(keys)
   key <- keys[str_sub(keys_no_extension, -6, -1) == this_week]
   
   if (is.null(key) || length(key) == 0) {
      stop("No file found for the specified week.")
   } else if (length(key) > 1) {
      stop("multiple week data available")
   }
   
   return(key)
}
