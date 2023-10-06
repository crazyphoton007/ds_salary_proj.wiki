library(rmarkdown)
library(aws.s3)
library(data.table)

args <- commandArgs(trailingOnly = TRUE)

## User input
if (length(args) < 2) {
  stop("Please provide the year and the type of report: +1/3 or +2/2.")
}

year <- args[1]

## Validate the year
if(!year %in% 2023:2030){
  stop("Invalid year provided. Please provide a year between 2023 and 2030.")
}

## Data filtering 
if (args[2] == "+1/3") {
  report_setting <- "+1/3"
  filter_condition <- "RM_Diff_1_3_Flag"
  report_suffix <- "1_3"
} else if (args[2] == "+2/2") {
  report_setting <- "+2/2"
  filter_condition <- "RM_Diff_2_2_Flag"
  report_suffix <- "2_2"
} else {
  stop("Invalid report type. Please provide +1/3 or +2/2.")
}

## Data preprocessing
object_name <- paste0("projects/nabd/commercial_report/NA_Corn_P4_CM_ByField_H2H_Daily_", year, ".csv")
df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = object_name))

df <- df[(get(filter_condition) == T | get(filter_condition) == 'TRUE')]

## Continue with the previous preprocessing steps
df[, HEAD_Trait := ifelse(CM_Trait_H %in% c('VT', "VT2", "TRE"), 'Above',
                          ifelse(CM_Trait_H %in% c('SS', "Qrome"), 'Above&Below',''))]
df[, Win_Lose := ifelse(Yield_Diff > 0, 1, 0)]
setnames(df, c("Loc_Field","HEAD_Trait"), c("loc","Trait_Package"))
df1 <- df[, HEAD_Trait := factor(Trait_Package, ordered = TRUE, levels = c("Above", "Above&Below"))]
df1[, c('adv','win_rate', 'data_points') := 
      list(mean(Yield_Diff, na.rm = TRUE), 
           sum(Win_Lose) / length(Win_Lose) * 100,
           length(Yield_Diff)),
    by = c('HEAD_Trait', 'Product_Stage_H')]

## Create a new environment to store the dataframes
env <- new.env()
env$df <- df
env$df1 <- df1

## Render the Rmd
outfile = paste0("NA_", year, "_Corn_Breeding_Performance_Report_", report_suffix, ".pdf")
rmarkdown::render("integrated-breeding-daily-file.Rmd", output_format = "pdf_document",
                  output_file = paste0('outputfiles_', year, '/breeding_', year, '/', outfile),
                  envir = env, params = list(report_setting = report_setting))
put_object(file = paste0('outputfiles_', year, '/breeding_', year, '/', outfile),
           bucket = "bay-breeding-np-nadit-635590664227/projects/nabd/commercial_report/corn/outputfiles/breeding_", year,
           object = outfile)
