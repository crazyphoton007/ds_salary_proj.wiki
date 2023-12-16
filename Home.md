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

unify_column_name(in_df_0,'upper')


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


nodename <- gsub("-","_",Sys.info()[['nodename']])
