library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
library(data.table)

args <- commandArgs(trailingOnly = TRUE)

if (length(args) != 2) {
  stop("Please provide both country and year.")
}

data_input <- tolower(args[1])
year <- args[2]

# Read and process data based on the input
if (data_input == "blue") {
  # Read "blue" data
  df <- data.table(s3read_using(FUN = read.csv,
                                stringsAsFactors = FALSE,
                                bucket = "bay-breeding-np-nadit-635590664227",
                                object = "projects/nabd/commercial_report/NA_reports_2023/NA_Corn_P1_P4_Performance_Summary/Corn_H2H_2023_data/test_short.csv"))
  df$PRODUCT_STAGE_H = df$EXP_STAGE_REF_ID
} else if (data_input == "blup") {
  # Read "blup" data
  df <- fread("/mnt/NA_Short_Corn_P1_P4_Performance_Summary_BLUP_YLD_Only_2023.csv")
  df$PRODUCT_STAGE_H = df$EXP_STAGE_REF_ID
  df$CROP_TRAIT_TYPE_C = df$CROP_TYPE_C
  # Also read "blue" data into df_blue
  df_blue <- data.table(s3read_using(FUN = read.csv,
                                     stringsAsFactors = FALSE,
                                     bucket = "bay-breeding-np-nadit-635590664227",
                                     object = "projects/nabd/commercial_report/NA_reports_2023/NA_Corn_P1_P4_Performance_Summary/Corn_H2H_2023_data/test_short.csv"))
  df_blue$PRODUCT_STAGE_H = df_blue$EXP_STAGE_REF_ID
} else {
  stop("Invalid data type. Please specify 'blue' or 'blup'.")
}

# Processing steps for "blue" or "blup" data
df_yield <- df[TRIAL_TYPE == 'Short' & TRAIT_CODE == 'GYLD_BE' & RM_DIFF_LESS_2_FLAG == 'TRUE' & CM_Trait_Matched_Flag == 'TRUE' & CHECK_TYPE == "True_Check"]
df_yield[, MARKET := factor(MARKET, levels = c("RM115", "RM110", "RM105", "RM100"))]
df_yield[, product_segment := ifelse(COUNTRY == "Canada", "Canada", product_segment)]
df_yield[, ADV_STATUS := gsub("-*", "", ADV_STATUS)]
df_yield[, RM_DIFF_LESS_2_FLAG := as.character(RM_DIFF_LESS_2_FLAG)]
df_yield[, CM_Trait_Matched_Flag := as.character(CM_Trait_Matched_Flag)]

# Additional processing for "blue" data if "blup" is selected
if (data_input == "blup") {
  df_yield_blue <- df_blue[TRIAL_TYPE == 'Short' & TRAIT_CODE == 'GYLD_BE' & RM_DIFF_LESS_2_FLAG == 'TRUE' & CM_Trait_Matched_Flag == 'TRUE' & CHECK_TYPE == "True_Check"]
  df_yield_blue[, MARKET := factor(MARKET, levels = c("RM115", "RM110", "RM105", "RM100"))]
  df_yield_blue[, product_segment := ifelse(COUNTRY == "Canada", "Canada", product_segment)]
  df_yield_blue[, ADV_STATUS := gsub("-*", "", ADV_STATUS)]
  df_yield_blue[, RM_DIFF_LESS_2_FLAG := as.character(RM_DIFF_LESS_2_FLAG)]
  df_yield_blue[, CM_Trait_Matched_Flag := as.character(CM_Trait_Matched_Flag)]
}

# Create a new environment and add df, df_blue (if exists), df_yield, and df_yield_blue (if exists)
env <- new.env()
env$df <- df
if (exists("df_blue")) {
  env$df_blue <- df_blue
}

env$df_yield <- df_yield

if (exists("df_yield_blue")) {
  env$df_yield_blue <- df_yield_blue
}

# Dynamically construct the output file path
output_dir <- paste0('outputfiles_', year, '/', data_input, '_', year, '/')
outfile = paste0("Corn_", year, "p1_p4_performance_summary_pipeline_", data_input, ".pdf")

# Create the directory if it doesn't exist
dir.create(output_dir, recursive = TRUE, showWarnings = FALSE)

# Render the RMarkdown document
rmarkdown::render(paste0("dynamic_short.Rmd"),
                  output_format = "pdf_document",
                  output_file = paste0(output_dir, outfile),
                  envir = env, params = list(data_input = data_input))
