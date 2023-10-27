library(data.table)
library(rmarkdown)
library(aws.s3)




date_to_week_mapping <- s3read_using(
  read.csv, 
  bucket = "bay-breeding-np-nadit-635590664227",
  object = "projects/nabd/commercial_report/soybean/inputfiles/commercial_2023/soybean_date_to_week_mapping.csv",
  stringsAsFactors = F
)

generate_current_week_filename <- function(bucket = "bay-breeding-np-nadit-635590664227", folder, date_to_week_mapping) {
  
  # date_to_week_mapping$date <- lubridate::mdy(date_to_week_mapping$date)
  this_week <- date_to_week_mapping %>% 
    filter(
      date == format(Sys.time(), "%Y-%m-%d"))
  
  
  this_week <- this_week[1, 2]
  
  list_objects <- get_bucket_df(bucket = bucket,
                                prefix = folder)
  keys <- list_objects$Key
  keys_no_extension <- tools::file_path_sans_ext(keys)
  key <- keys[str_sub(keys_no_extension, -6, -1) == this_week]
  if(length(key) == 1) {
    return(key)
  } else if (length(key) > 1) {
    stop("mutiple week data available")
  }
  return(key)
}



file_name <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2023_weeklydata/",
                                            date_to_week_mapping = date_to_week_mapping)

file_name_previous <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2022_weeklydata/",
                                                     date_to_week_mapping = date_to_week_mapping)

file_name_previous_yr3 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2021_weeklydata/",
                                                         date_to_week_mapping = date_to_week_mapping)

file_name_previous_yr4 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2020_weeklydata/",
                                                         date_to_week_mapping = date_to_week_mapping)

file_name_previous_yr5 <- generate_current_week_filename(folder = "projects/nabd/commercial_report/soybean/soy_H2H_2019_weeklydata/",
                                                         date_to_week_mapping = date_to_week_mapping)

dfS <- s3read_using(FUN = read.csv,
                    bucket = "bay-breeding-np-nadit-635590664227",
                    object = file_name, 
                    stringsAsFactors = F)

if(length(file_name_previous) == 0) {
  dfS.previous <- dfS[0, ]
} else {
  dfS.previous <- s3read_using(FUN = read.csv,
                               bucket = "bay-breeding-np-nadit-635590664227",
                               object = file_name_previous, stringsAsFactors = F)
}

if(length(file_name_previous_yr3) == 0) {
  dfS.previous.yr3 <- dfS[0, ]
} else {
  dfS.previous.yr3 <- s3read_using(FUN = read.csv,
                                   bucket = "bay-breeding-np-nadit-635590664227",
                                   object = file_name_previous_yr3, stringsAsFactors = F)
}

if(length(file_name_previous_yr4) == 0) {
  dfS.previous.yr4 <- dfS[0, ]
} else {
  dfS.previous.yr4 <- s3read_using(FUN = read.csv,
                                   bucket = "bay-breeding-np-nadit-635590664227",
                                   object = file_name_previous_yr4, stringsAsFactors = F)
}

Error: Error in date_to_week_mapping %>% filter(date == format(Sys.time(), "%Y-%m-%d")) : 
  could not find function "%>%"