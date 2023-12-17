 st_column <- reactive({

        input$st_columns %>% 
            str_replace_all(",", ";") %>% 
            rlang::parse_exprs()
    })

    
    z_data_0 <- reactive ({
        
        
        y <- y_data()[,SEASON:=as.character(SEASON)]  
        setkey(y)
        # key(y)
        setkey(in_df)
        
        selected_crop <- y$CROP[1]
        
 
        df0 <- merge(y,in_df)[,#c('HOMESITE_NAME','FIELD_NAME','STATE','COUNTY','TRAIT','PRODUCT','RM','V_TRAIT','BRAND_NAME', 'POPULATION_PRESCRIBED')
                              c('HOMESITE_NAME','FIELD_NAME','STATE','COUNTY', 'TRAIT','PRODUCT','RM', 'V_TRAIT','BRAND_NAME')
                               ][,
                                 `:=`(ENTRY_MEAN1=round(mean(V_TRAIT,na.rm=TRUE),2), IDX=1:.N),

                                by=c('HOMESITE_NAME','FIELD_NAME','STATE','COUNTY','TRAIT','PRODUCT','BRAND_NAME')
                                    ][IDX==1,][order(HOMESITE_NAME,FIELD_NAME,STATE,COUNTY, RM,PRODUCT,BRAND_NAME,-TRAIT)]

        
        df1<-data.table::dcast.data.table(df0,

                                          HOMESITE_NAME+FIELD_NAME+STATE+COUNTY+PRODUCT+RM+BRAND_NAME ~ TRAIT,
                                          value.var=list('V_TRAIT') 
        )
        
        
        df<-df1
        
        if (selected_crop %in% c('Corn','Soybeans')) {
            
            # if MST_BE, TWT_BE, and YLD_BE are always required even if there is no data
            if (! ('GYLD_BE' %in% names(df))) {
              df <- df[,GYLD_BE:=NA]
            }
            if (! ('MST_BE' %in% names(df))) {
                # df <- df %>% dplyr::mutate(MST_BE=NA)
                df <- df[,MST_BE:=NA]
            }
            if (! ('TWT_BE' %in% names(df))) {
                # df <- df %>% dplyr::mutate(TWT_BE=NA)
                df <- df[,TWT_BE:=NA]
            }
        }
        
        if (selected_crop %in% c('Cotton')) {
            
            # if MST_BE, TWT_BE, and YLD_BE are always required even if there is no data
            if (! ('LP' %in% names(df))) {
                df <- df[,LP:=NA]
            }
            if (! ('LYLD_BE' %in% names(df))) {
              df <- df[,LYLD_BE:=NA]
            }
            if (! ('SDCYLD_BE' %in% names(df))) {
                df <- df[,SDCYLD_BE:=NA]
            }
        }
        
        
        if (selected_crop %in% c('Wheat')) {
          
          # if MST_BE, TWT_BE, and YLD_BE are always required even if there is no data
          if (! ('GYLD_BE' %in% names(df))) {
            df <- df[,GYLD_BE:=NA]
          }
          if (! ('MST_BE' %in% names(df)) &  ('MST' %in% names(df))) {
            df <- df[,MST_BE:=MST]
          }
          if (! ('TWT_BE' %in% names(df))) {
            df <- df[,TWT_BE:=NA]
          }
          
        }
        
        if (selected_crop %in% c('OSR-Canola')) {
          
          # if MST_BE, TWT_BE, and YLD_BE are always required even if there is no data
          if (! ('GYLD_BE' %in% names(df))) {
            df <- df[,GYLD_BE:=NA]
          }
          if (! ('MST_BE' %in% names(df))) {
            df <- df[,MST_BE:=NA]
          }
          if (! ('TWT_BE' %in% names(df))) {
            df <- df[,TWT_BE:=NA]
          }
          
        }
        
        
        df
    })