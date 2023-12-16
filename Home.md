# Define file names
log_file <- 'V_GPP_USER_LOG.csv'
global_allowed_user_file <- 'V_GLOBAL_GPP_ALLOWED_USER.csv'
gpp_file <- 'velocity_product_performance_detail.csv'
product_trait_file <- 'GPP_PRODUCT_TRAIT.csv'

# Function to update the latest versions of files
get_latest(log_file, app_dir)
get_latest(global_allowed_user_file, app_dir)
get_latest(gpp_file, app_dir)
get_latest(product_trait_file, app_dir)

# Read and process the global_allowed_user_file
global_allowed_user_file_path <- paste0(app_dir, '/', global_allowed_user_file)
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

# Check for the existence of product_trait_file and read it
product_trait_file_path <- paste0(app_dir, '/', product_trait_file)
if (file.exists(product_trait_file_path)) {
    product_trait_df <- read.csv(product_trait_file_path, na.strings = c(''), stringsAsFactors = FALSE)
    # Further processing can be done here if necessary
} else {
    warning("Product trait file not found: ", product_trait_file_path)
}
