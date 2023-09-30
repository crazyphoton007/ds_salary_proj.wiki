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


# Get the current year or set it manually
# current_year <- as.numeric(format(Sys.time(), "%Y"))
# Uncomment the line below and set the year manually if needed

# input_year <- readline(prompt = "Please enter the current year: ")
# 
# current_year <- as.numeric(input_year)
# if(is.na(current_year) || current_year < 2022 || current_year > as.numeric(format(Sys.time(), "%Y"))) {
#   cat("Oups you have entered invalid year. Please enter a valid year.")
# }


current_year_input <- readline(prompt = "Please enter the current year: ")

if (current_year_input == "" || 
    is.na(as.numeric(current_year_input)) || 
    as.numeric(current_year_input) < 2022 || 
    as.numeric(current_year_input) > 2028) {
  stop("Please enter a valid year between 2022 and 2028.")
} else {
  current_year <- as.numeric(current_year_input)
}


# Create a named list to store file names
file_names <- list()
# Then your loop:
for (i in 0:4) {
  print(paste("Entering loop for i:", i))
  
  year <- current_year - i
  folder_path <- sprintf("projects/nabd/commercial_report/corn/corn_H2H_%d_weeklydata/", year)
  file_name <- generate_current_week_filename(folder = folder_path, date_to_week_mapping = date_to_week_mapping)
  
  if (i == 0) {
    name <- "file_name"
  } else if (i == 1) {
    name <- "file_name_previous"
  } else {
    name <- paste0("file_name_previous_", i, "years")
  }
  
  print(paste("Vikas take a look on the value", i, "is:", name))
  file_names[[name]] <- file_name
}

# Accessing the file names
current_file <- file_names$file_name
previous_file <- file_names$file_name_previous
previous_2years_file <- file_names$file_name_previous_2years
previous_3years_file <- file_names$file_name_previous_3years
previous_4years_file <- file_names$file_name_previous_4years

# Validate current_file before using
if(is.null(current_file)) {
  stop("The current file is NULL. Ensure it exists in the S3 bucket.")
}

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

this_week <- "week00" 

# Based on user choice, process data and adjust output Rmd filename
if (choice == "commercial-report_1_3_with_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_1_3_without_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_2_2_with_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice == "commercial-report_2_2_without_comments") {
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else {
  stop("Invalid choice. Please enter a valid report name")
}

df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']

# Assuming the function generate_summary_tables_moisture() is available in the environment
# df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")

st = format(Sys.time(), "%b_%d_%Y")
# outfile_pdf = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_", str_sub(outfile, start = 1, end = -5), "_", st, "_", this_week, ".pdf")
# outfile_pdf = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_", choice, "_", st, "_", this_week, ".pdf")



outfile_pdf = paste0("NA_", current_year, "_Corn_Commercial_Product_Performance_Report_", choice, "_", st, "_", this_week, ".pdf")


# Prepare the environment for rendering the Rmd
env <- new.env()
env$df <- df
env$df.d.p <- df.d.p
env$file_name_previous <- previous_file
env$file_name_previous_previous <- previous_2years_file
env$file_name_previous_4years <- previous_3years_file
env$file_name_previous_5years <- previous_4years_file


include_comments <- grepl("with_comments", choice)
rmarkdown::render(outfile, output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile_pdf),
                  envir = env, params = list(include_comments = include_comments))

