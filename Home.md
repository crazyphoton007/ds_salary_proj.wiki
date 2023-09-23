# install.packages("aws.s3")
# install.packages("aws.s3", repos = "https://cran.rstudio.com/", type = "source")
# install.packages("ggpubr", repos = "https://cran.rstudio.com/", type = "source")

library(rmarkdown)
library(ggpubr)
library(aws.s3)
library(tidyverse)
Sys.setenv(TZ = "America/Chicago")

date_to_week_mapping <- s3read_using(
  read.csv,
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)

this_week <- date_to_week_mapping %>%
  filter(
    date == format(Sys.time(), "%Y-%m-%d")
  )

# overwrite this week for testing : WARNING - make sure to comment this out
this_week <- "week99"

st = format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_", st, "_", this_week, ".pdf")

# Code from the Rmd chunk

generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  # ... [rest of the function definition]
  # No changes needed here, it remains as it was
}

file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
                                            date_to_week_mapping = date_to_week_mapping)

file_name_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2022_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2021_weeklydata/",
                                                              date_to_week_mapping = date_to_week_mapping)

file_name_previous_4years <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2020_weeklydata/",
                                                            date_to_week_mapping = date_to_week_mapping)

file_name_previous_5years <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2019_weeklydata/",
                                                            date_to_week_mapping = date_to_week_mapping)

df <- data.table(s3read_using(FUN = read.csv,
                              bucket = "bay-breeding-np-nadit-635590664227",
                              object = file_name,
                              stringsAsFactors = F,
                              )
              )

df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")

# Rendering the Rmd file
rmarkdown::render("commercial-report.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = new.env())
