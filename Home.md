ejkng,EU, Romania,vikasdeep.shukla.ext@bayer.com,VIKAS SHUKLA,TOM
ejkng,NA,USA,vikasdeep.shukla.ext@bayer.com,VIKAS SHUKLA,TOM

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


#unit_df <- fread(paste0(app_dir,'/',uom_file),na.strings = c(''))
product_trait_df <- fread(paste0(app_dir,'/',product_trait_file),na.strings = c('','#N/A'))



in_df_0 <- fread(paste0(app_dir,'/',gpp_file)
                 , na.strings = c('')
)[!(product %chin% c('NO-DATA')),
  ][,`:=`(rm=ifelse(is.na(rm),NA,rm)
          # ,stage=crop_material_stage
          #,crop=crops
          #,product=product_name
          ,region=ifelse(is.na(region),'NA',region)
         # ,trait=questioncode
          ,num_value=v_trait
  ),
  ][,planting_year:=as.character(planting_year),
    ]

unify_column_name(in_df_0,'u')


in_df <- merge(in_df_0,
               product_trait_df,
               by=c('REGION','CROP','PRODUCT'),all.x=T)[
                   ]




choice_column_v <- c('CROP','PLANTING_YEAR','SEASON','STAGE','REGION','TRAIT', 'V_TRAIT', 'COUNTRY','STATE','COUNTY','OWNERS','HOMESITE_NAME','FIELD_NAME','RM','BRAND_NAME','PRODUCT') # SET_RM

# need to modify line with output$x if modified

#choice_df <- in_df[,..choice_column_v]
choice_df <- in_df_0[,..choice_column_v]

setkey(choice_df)
choice_df <- unique(choice_df)

default_crop <- 'Corn'



default_region <- 'NA'
#default_country <- 'USA'
default_country <- "United States of America"