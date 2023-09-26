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