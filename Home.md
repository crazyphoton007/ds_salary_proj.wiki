library(data.table)
library(rmarkdown)
library(aws.s3)

args <- commandArgs(trailingOnly = TRUE)

# Ensure there are enough arguments passed
if (length(args) != 2) {
  stop("Please provide both country and year.")
}


country <- tolower(args[1])
year <- args[2]

# Read the data from the S3 bucket
dfS <- data.table(s3read_using(FUN = read.csv,
                               bucket = "bay-breeding-np-nadit-635590664227",
                               object = paste0("projects/nabd/commercial_report/NA_Soybean_P3_P4_ByField_H2H_Daily_", year, ".csv")))

# Preprocess data for USA
dfS.usa <- dfS[Product_Country_Flag == 'USA']
dfS.usa[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.usa[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("00","0","1","2","3","4","5","6","7+"))]
dfS.usa[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y2"))]

# Preprocess data for Canada
dfS.can <- dfS[Product_Country_Flag == 'CAN']
dfS.can[, Prod_RM_Group := gsub("'", "", Prod_RM_Group)]
dfS.can[, Prod_RM_Group := factor(Prod_RM_Group, levels = c("000", "00","0","1","2","3","4","5","6","7+"))]
dfS.can[, CM_Trait_H := factor(CM_Trait_H, levels = c("ENLIST E3","XF","RR2X","RR2Y"))]

# Create a new environment
env <- new.env()

# Assign data based on country to the environment
if (country == "usa") {
  country_name = "US"
  env$df <- dfS.usa
  env$dfS.usa <- dfS.usa
} else if (country == "can") {
  country_name = "Canada"
  env$df <- dfS.can
  env$dfS.can <- dfS.can
} else {
  stop("Invalid country specified.")
}

# Render the Rmd file using the specified environment
st <- format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_", year, "_Soy_Breeding_Performance_Report_", toupper(country), "_", st, ".pdf")
rmarkdown::render(paste0("test.Rmd"),
                  output_format = "pdf_document",
                  output_file = paste0('outputfiles_2023/breeding_2023/', outfile),
                  envir = env, params = list(country = country, country_name = country_name))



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
  
  list_objects <- get_bucket_df(bucket = bucket, prefix = folder)
  
  matched_files <- grep(this_week, list_objects$Key, value = TRUE)
  
  # print(matched_files) # Adding this line to print and verify matched files
  
  if (length(matched_files) == 0) {
    stop(sprintf("No file found with the tag %s in the folder %s.", this_week, folder))
  }
  
  if (length(matched_files) > 1) {
    last_modified_dates <- list_objects$LastModified[match(matched_files, list_objects$Key)]
    latest_file <- matched_files[which.max(as.POSIXct(last_modified_dates, format="%Y-%m-%d %H:%M:%S"))]
    return(latest_file)
  }
  
  return(matched_files[1])
}

## command line arguments
args <- commandArgs(trailingOnly = TRUE)

if(length(args) < 2) {
  stop("Please provide both the year and report type as arguments.")
}
this_week = "week00"

## set argument
current_year_input <- args[1]
choice <- args[2]

if (current_year_input == "" || 
    is.na(as.numeric(current_year_input)) || 
    as.numeric(current_year_input) < 2022 || 
    as.numeric(current_year_input) > 2028) {
  stop("Please enter a valid year between 2022 and 2028.")
} else {
  current_year <- as.numeric(current_year_input)
}

file_names <- list()
for (i in 0:4) {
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

current_file <- file_names$file_name
previous_file <- file_names$file_name_previous
previous_2years_file <- file_names$file_name_previous_2years
previous_3years_file <- file_names$file_name_previous_3years
previous_4years_file <- file_names$file_name_previous_4years

if(is.null(current_file)) {
  stop("The current file is NULL. Ensure it exists in the S3 bucket.")
}

df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = current_file,
                              stringsAsFactors = F))

#### Determine report_setting based on user choice
if (choice %in% c("commercial-report_1_3_with_comments", "commercial-report_1_3_without_comments")) {
  report_setting <- "+1/-3"
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_1_3_Flag == T | RM_Diff_1_3_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else if (choice %in% c("commercial-report_2_2_with_comments", "commercial-report_2_2_without_comments")) {
  report_setting <- "+2/-2"
  df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
  outfile = "integrated_file.Rmd"
  
} else {
  stop("Invalid choice. Please enter a valid report name")
}

df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']

st = format(Sys.time(), "%b_%d_%Y")

outfile_pdf = paste0("NA_", current_year, "_Corn_Commercial_Product_Performance_Report_", choice, "_", st, "_", this_week, ".pdf")



env <- new.env()
env$df <- df
env$df.d.p <- df.d.p
env$file_name_previous <- previous_file
env$file_name_previous_previous <- previous_2years_file
env$file_name_previous_4years <- previous_3years_file
env$file_name_previous_5years <- previous_4years_file
env$current_year = current_year

include_comments <- grepl("with_comments", choice)
rmarkdown::render(outfile, output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile_pdf),
                  envir = env, params = list(include_comments = include_comments, report_setting = report_setting))



Rscript run-report-commercial-file.R 2023 commercial-report_1_3_without_comments