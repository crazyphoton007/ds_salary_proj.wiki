update_and_get_latest <- function(file_names, app_dir) {
    for (file_name in file_names) {
        get_latest(file_name, app_dir)
    }
}

# Files to update
file_names <- c('V_GPP_USER_LOG.csv', 
                'V_GLOBAL_GPP_ALLOWED_USER.csv',
                'velocity_product_performance_detail.csv', 
                'GPP_PRODUCT_TRAIT.csv')

# Update files
update_and_get_latest(file_names, app_dir)

# Read and process global_allowed_user_file
global_allowed_user_file <- file.path(app_dir, 'V_GLOBAL_GPP_ALLOWED_USER.csv')
global_allowed_user_df_0 <- read.csv(global_allowed_user_file, na.strings = c(''), stringsAsFactors = FALSE) %>%
    dplyr::mutate(USER_ID = tolower(CWID), EMAIL = tolower(EMAIL), USER_ID_V = paste0(USER_ID, '_v')) %>%
    dplyr::select(REGION, USER_ID, EMAIL, USER_ID_V) %>%
    dplyr::distinct()
