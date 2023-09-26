library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
library(data.table)

Sys.setenv(TZ = "America/Chicago")

# Load date-to-week mapping
date_to_week_mapping <- s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)

generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
    # ... (the contents of your function here, unchanged)
}

# Get the current year or set it manually
current_year <- as.numeric(format(Sys.time(), "%Y"))
# Uncomment the line below and set the year manually if needed
# current_year <- 2024 

# Create a named list to store file names
file_names <- list()

# Loop backward to get file names
for (i in 0:4) {
    year <- current_year - i
    folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
    file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
    name <- paste0("file_name_", ifelse(i == 0, "", paste0("previous_", ifelse(i > 1, paste0(i, "years"), ""))))
    file_names[[name]] <- file_name
}

# Accessing the file names
current_file <- file_names$file_name
previous_file <- file_names$file_name_previous
previous_2years_file <- file_names$file_name_previous_2years
previous_3years_file <- file_names$file_name_previous_3years
previous_4years_file <- file_names$file_name_previous_4years

# Load data from S3 bucket
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = current_file,
                              stringsAsFactors = F))

# Prompt user for input
choice <- readline(prompt = "Please enter the type of report (options:
                   commercial-report_1_3_with_comments,
                   commercial-report_1_3_without_comments,
                   commercial-report_2_2_with_comments, commercial-report_2_2_without_comments): ")

# Based on user choice, process data and adjust output Rmd filename
# ... (and the rest of your code)


generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
   
   # Set this_week for testing (If you have an actual logic to determine this_week, replace it here)
   this_week <- "week00"
   
   potential_filename <- paste0(folder, this_week, ".csv") # Assuming .csv extension
   
   # Try fetching the file
   result <- tryCatch({
       s3read_using(FUN = read.csv,
                    bucket = bucket,
                    object = potential_filename,
                    stringsAsFactors = F)
   }, error = function(e) NULL)
   
   if(is.null(result)) {
     stop("No file found for the specified week.")
   } 
   
   return(potential_filename)
}
