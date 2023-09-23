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
# this_week <- this_week[1, 2]

# overwrite this week for testing : WARNING - make sure to comment this out
this_week <- "week99"

st=format(Sys.time(), "%b_%d_%Y")
outfile = paste0("NA_2023_Corn_Commercial_Product_Performance_Report_RM2_2_",st, "_", this_week, ".pdf")
rmarkdown::render("commercial-report.Rmd", output_format = "pdf_document",
                  output_file = paste0("outputfiles_2023/commercial_2023/", outfile),
                  envir = new.env())




```{r data}
date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/corn/inputfiles/commercial_2023/corn_date_to_week_mapping.csv",
  stringsAsFactors = F
)
generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  
  this_week <- date_to_week_mapping %>% 
    filter(
      date == format(Sys.time(), "%Y-%m-%d") 
    )
  this_week <- this_week[1, 2]
  ####################################################################################
  # overwrite this week for testing. To DO: this line will be comment out
  #this_week <- "week99"
  ####################################################################################
  list_objects <- get_bucket_df(bucket = bucket,
           prefix = folder)
  keys <- list_objects$Key
  keys_no_extension <- tools::file_path_sans_ext(keys)
  key <- keys[str_sub(keys_no_extension, -6, -1) == this_week] #Attention: when this_week is 6 characters, ie.'week00', 'week01', 'week02', 'week03' etc. need to uncomment this line
 # key <- keys[str_sub(keys_no_extension, -7, -1) == this_week] # when this_week is 7 characters: 'week0-1', 'week0-2'
  if(length(key) == 1) {
    return(key)
  } else if (length(key) > 1) {
    stop("mutiple week data available")
  }
  return(key)
}
# file_name_current <- generate_current_week_filename(folder = "projects/nabd/commercial_report/corn/corn_H2H_2023_weeklydata/",
#                                             date_to_week_mapping = date_to_week_mapping)
 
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
 
# current year data: 2023
df<- data.table(s3read_using(FUN = read.csv,
              bucket = "bay-breeding-np-nadit-635590664227",
              object = file_name,
              stringsAsFactors = F,
              )
              )
 
#df <- df[0, ]
df <- df[Yld_Diff_Less100_flag == T & (RM_Diff_2_Flag == T | RM_Diff_2_Flag == 'TRUE')]
df.d.p <- df[BRAND_GROUP_H == 'Dekalb' & BRAND_GROUP_C == 'Pioneer']
df.rm.d.p <- generate_summary_tables_moisture(df.d.p, by = "Prod_RM_Group")
 
```
 
 