log_file <- paste0('V_GPP_USER_LOG.csv')
get_latest(log_file,app_dir)
# put_latest(log_file,app_dir)


global_allowed_user_file <- 'V_GLOBAL_GPP_ALLOWED_USER.csv'
get_latest(global_allowed_user_file,app_dir)


#gpp_file <- "velocity_product_performance_detail.txt"
gpp_file <- "velocity_product_performance_detail.csv"
get_latest(gpp_file,app_dir)

# uom_file <- 'unit_conversion.txt'
# get_latest(uom_file,app_dir)
# 
product_trait_file <- 'GPP_PRODUCT_TRAIT.csv'
get_latest(product_trait_file,app_dir)

global_allowed_user_df_0 <- read.csv(paste0(app_dir,'/',global_allowed_user_file),na.strings = c(''),stringsAsFactors = F) %>% 
    dplyr::mutate(USER_ID=tolower(CWID),EMAIL=tolower(EMAIL), USER_ID_V=paste0(USER_ID,'_v')) %>% 
    dplyr::select(REGION,USER_ID,EMAIL,USER_ID_V)  %>% 
    dplyr::distinct() # %>%


global_allowed_user_df <-
    rbind(global_allowed_user_df_0,
          global_allowed_user_df_0 %>%
              dplyr::mutate(USER_ID='nobody',EMAIL='nobody@bayer.com',USER_ID_V='nobody_v')  %>%
              dplyr::distinct() %>% 
              dplyr::filter(REGION %in% c('NA','LA','EU','AP','AF')) # with all region it works
              # dplyr::filter(REGION %in% c('NA','AF')) # not working due to final_choice_df, fixed now, working OK
              #dplyr::filter(REGION %in% c('EU','NA')) # not working due to final_choice_df, fixed now, working OK
          # dplyr::filter(REGION %in% c('EU','N_A')) # not working due to final_choice_df, fixed now, working OK
    ) %>% 
    dplyr::distinct()