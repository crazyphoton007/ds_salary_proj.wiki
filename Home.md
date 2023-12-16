update_files <- function(file_names, app_dir) {
    for (file_name in file_names) {
        get_latest(file_name, app_dir)
    }
}

# List of files to update
files_to_update <- c('V_GPP_USER_LOG.csv',
                     'V_GLOBAL_GPP_ALLOWED_USER.csv',
                     'velocity_product_performance_detail.csv',
                     'GPP_PRODUCT_TRAIT.csv')

# Update files
update_files(files_to_update, app_dir)

# Processing the global_allowed_user_file
global_allowed_user_file_path <- file.path(app_dir, 'V_GLOBAL_GPP_ALLOWED_USER.csv')
global_allowed_user_df_0 <- read.csv(global_allowed_user_file_path, na.strings = c(''), stringsAsFactors = FALSE) %>%
    dplyr::mutate(USER_ID = tolower(CWID), EMAIL = tolower(EMAIL), USER_ID_V = paste0(USER_ID, '_v')) %>%
    dplyr::select(REGION, USER_ID, EMAIL, USER_ID_V) %>%
    dplyr::distinct()

# Further processing of global_allowed_user_df_0
global_allowed_user_df <- rbind(global_allowed_user_df_0,
                                global_allowed_user_df_0 %>%
                                    dplyr::mutate(USER_ID = 'nobody', EMAIL = 'nobody@bayer.com', USER_ID_V = 'nobody_v') %>%
                                    dplyr::distinct() %>%
                                    dplyr::filter(REGION %in% c('NA', 'LA', 'EU', 'AP', 'AF'))
                                ) %>%
    dplyr::distinct()
