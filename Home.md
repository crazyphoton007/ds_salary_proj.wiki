# Helper Functions
unify_column_name <- function(df, u_or_l = 'l', replacement_of_non_alnum = '_') {
  column_names <- names(df)
  processed_names <- switch(
    u_or_l,
    'l' = tolower(column_names),
    'u' = toupper(column_names)
  )
  processed_names <- gsub("[^[:alnum:]]+", replacement_of_non_alnum, processed_names)
  setnames(df, column_names, processed_names)
}

get_latest <- function(fileName, app_dir, targetBucket, targetPath) {
  savedObject <- file.path(app_dir, fileName)
  targetObject <- file.path(targetPath, fileName)
  
  last_modified <- unlist(list(attributes(head_object(targetObject, bucket = targetBucket))[["last-modified"]]))
  timestampfile <- file.path(app_dir, paste0(fileName, "_last_modified_", ".txt"))
  
  old_last_modified <- if (file.exists(timestampfile)) readLines(timestampfile) else ''
  if (!identical(last_modified, old_last_modified)) {
    save_object(targetObject, bucket = targetBucket, file = savedObject)
    write(last_modified, file = timestampfile, ncolumns = 1, append = FALSE, sep = "")
  }
}

put_latest <- function(fileName, app_dir, targetBucket, targetPath, maxRetries = 5) {
  savedObject <- file.path(app_dir, fileName)
  targetObject <- file.path(targetPath, fileName)
  last_modified <- as.character(file.info(savedObject)$ctime)
  timestampfile <- file.path(app_dir, paste0(fileName, "_last_modified_", ".txt"))
  
  old_last_modified <- if (file.exists(timestampfile)) readLines(timestampfile) else ''
  if (!identical(last_modified, old_last_modified)) {
    uploadStatus <- FALSE
    for (retryCount in 1:maxRetries) {
      if (!uploadStatus) {
        uploadStatus <- put_object(file = savedObject, object = targetObject, bucket = targetBucket, headers = list(`x-amz-server-side-encryption` = 'AES256'))
        if (uploadStatus) break
      }
    }
    if (uploadStatus) write(last_modified, file = timestampfile, ncolumns = 1, append = FALSE, sep = "")
    else print("Upload problem")
  }
}

# Main Script
curr_year <- as.integer(format(Sys.time(), "%Y"))
top_dir <- here::here()
repo_dir <- '/repos/v_product_performance_report'
file_to_search_for_dir <- 'app.R'

app_dir <- ifelse(
  file.exists(file.path(top_dir, file_to_search_for_dir)),
  top_dir,
  ifelse(
    file.exists(file.path(top_dir, 'inst', 'app', file_to_search_for_dir)),
    file.path(top_dir, 'inst', 'app'),
    ifelse(
      file.exists(file.path(repo_dir, 'inst', 'app', file_to_search_for_dir)),
      file.path(repo_dir, 'inst', 'app'),
      'NOT_SURE_WHERE_IS_APP_DIR'
    )
  )
)

# S3 Bucket and Path
targetBucket <- 'bay-breeding-np-nadit-635590664227'
targetPath <- '/applications/R_SHINY/product_performance'

# File Operations
log_file <- 'V_GPP_USER_LOG.csv'
get_latest(log_file, app_dir, targetBucket, targetPath)

global_allowed_user_file <- 'V_GLOBAL_GPP_ALLOWED_USER.csv'
get_latest(global_allowed_user_file, app_dir, targetBucket, targetPath)

gpp_file <- "velocity_product_performance_detail.csv"
get_latest(gpp_file, app_dir, targetBucket, targetPath)

product_trait_file <- 'GPP_PRODUCT_TRAIT.csv'
get_latest(product_trait_file, app_dir, targetBucket, targetPath)

# Data Processing
global_allowed_user_df <- read.csv(file.path(app_dir, global_allowed_user_file), na.strings = c(''), stringsAsFactors = FALSE) %>%
  dplyr::mutate(USER_ID = tolower(CWID), EMAIL = tolower(EMAIL), USER_ID_V = paste0(USER_ID, '_v')) %>%
  dplyr::select(REGION, USER_ID, EMAIL, USER_ID_V) %>%
  dplyr::distinct()

# Add 'nobody' user
global_allowed_user_df <- rbind(
  global_allowed_user_df,
  global_allowed_user_df %>%
    dplyr::mutate(USER_ID = 'nobody', EMAIL = 'nobody@bayer.com', USER_ID_V = 'nobody_v') %>%
    dplyr::distinct() %>%
    dplyr::filter(REGION %in% c('NA', 'LA', 'EU', 'AP', 'AF')) %>%
    dplyr::distinct()
)

product_trait_df <- fread(file.path(app_dir, product_trait_file), na.strings = c('','#N/A'))

# Load and process data
in_df_0 <- fread(file.path(app_dir, gpp_file), na.strings = c('')) %>%
  .[!(product %chin% c('NO-DATA')), ] %>%
  .[, `:=`(rm = ifelse(is.na(rm), NA, rm), region = ifelse(is.na(region), 'NA', region), num_value = v_trait), ] %>%
  .[, planting_year := as.character(planting_year), ]

unify_column_name(in_df_0, 'u')

# Continue with further processing and UI/Server setup...
