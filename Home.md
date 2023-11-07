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