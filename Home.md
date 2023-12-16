server <- function(input, output, session) {
    
    # Monsanto server
    userMonsanto<-reactive({
        user1<-ifelse(is.null(session$user),'nobody',tolower(session$user))
        print(paste('HERE1',user1))
        user1
    })
    
    # Amazon AWS environment
    userAmazon<-reactive({
        query <- parseQueryString(session$clientData$url_search)
        user2 <- ifelse(is.null(query$user),'nobody',tolower(query$user))
        print(paste('HERE2',user2))
        user2
        
    })
    
    curUser <- reactive ({
        if(userMonsanto() == 'nobody') {
            if(userAmazon() == 'nobody') {
                uid = 'nobody'
            } else {
                uid = userAmazon()
            }
        } else {
            uid = userMonsanto()
        }
        print(paste('HERE:',uid))
        uid
    })
    
    # show the rows of the column REGION, could be expanded to include other columns for finer control if needed
    allowedToView_df <- reactive({
        thisUser <- curUser()
        # thisUser <- 'nobody'
        # thisUser <- 'xxli4_v'
        viewUser<- global_allowed_user_df %>%
            dplyr::filter( (EMAIL==thisUser) | (USER_ID==thisUser) | (USER_ID_V==thisUser) ) %>% 
            # dplyr::filter( (USER_ID=='nobody') | (USER_ID_V=='nobody_v') ) %>% 
            dplyr::select(-c(USER_ID,USER_ID_V,EMAIL)) 
        
        # viewUser <- as.data.frame(unclass(viewUser)) 
        
        # viewUser[sapply(viewUser, is.character)] <- lapply(viewUser[sapply(viewUser, is.character)], as.factor)
        return(viewUser)
    })
    
    
    
    output$user <- renderText({
        # fwrite(data.frame(USER='nobody',TIME=format(Sys.time(), "%Y%m%d%H%M%S")), paste0(app_dir,'/',log_file),append=T)
        get_latest(log_file,app_dir)
        fwrite(data.frame(USER=curUser(),NODE=nodename,DATE_TIME=format(Sys.time(), "%Y%m%d%H%M%S"),DOWNLOAD=NA), paste0(app_dir,'/',log_file),append=T)
        put_latest(log_file,app_dir)
        
        paste0("welcome ",curUser())
        # paste0("welcome ",paste(viewUser$REGION,sep=",",collapse="_"))
        # paste0("welcome ",paste(allowedToView_df()$REGION,sep=",",collapse="_"))
    })
    
    
    # may add a filtering step to filter data to keep only rows of with grower codes matching the users prog_code
    
    final_choice_df <- reactive({
        user_df <- allowedToView_df()
        # user_df <- viewUser
        
        f_choice_df_0 <- merge(choice_df, 
                               user_df,
                               by=c('REGION')
        )[,..choice_column_v
          ]
        setkey(f_choice_df_0)
        f_choice_df <- unique(f_choice_df_0)
        
 
        
        f_choice_df
    })
    
    
    # output$x <- renderDT({if (allowedToView()) {  
    output$x <- renderDT({ if (1==1) {  
        
        ff_choice_df <- final_choice_df()
        # ff_choice_df <- f_choice_df
        
        dt <- DT::datatable(
            # final_choice_df(),
            ff_choice_df[,SEASON:=factor(ff_choice_df$SEASON,levels=sort(unique(ff_choice_df$SEASON),decreasing=T))
                         # ][,PLANTING_YEAR:=factor(ff_choice_df$PLANTING_YEAR,levels=sort(unique(ff_choice_df$PLANTING_YEAR),decreasing=T))
                           ],
            # choice_df,
            #colnames = c('model' = 1),
            filter = list(position = 'top', clear = FALSE),
            options = list(
                pageLength = 5,
                # search = list(regex = TRUE, caseInsensitive = FALSE, search = 'M[ae]'),
                searchCols = list(
                    NULL,
                    list(search = default_crop),
                    list(search = curr_year_c),
                    # list(search = default_season),
                    NULL,
                    # list(search = default_region),
                    NULL,
                    #list(search = default_country),
                    NULL,
                    NULL, NULL, NULL, NULL,NULL,NULL,
                    NULL,NULL
                    # list(search = '["automatic"]')
                )
            )
        )
    }}, server=TRUE)
    
    
    
    # only allow this reactive to be updated when the button is pressed
    y_data <- eventReactive(input$submit_selectedData, {
 
        this_choice_df <- final_choice_df()
        
        if (! is.null(input$x_rows_selected)) {
            this_choice_df[input$x_rows_selected, ]
        } else if(! is.null(input$x_rows_all)){
            this_choice_df[input$x_rows_all, ]
        }else {
            return(NULL)
        }
    })
    

    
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
    
    z_data <- reactive ({
        v_column <- st_column()
      #  v_rep <- minimum_rep()
        
        zdf0 <- z_data_0() #%>% # as_tibble() %>%
        

        
        # Cotton
        if (('LP' %in% names(zdf0)) && ('LYLD_BE' %in% names(zdf0)) && ('SDCYLD_BE' %in% names(zdf0))) {
            zdf <- zdf0 %>% 

              dplyr::mutate(LYLD=LYLD_BE, YLD=SDCYLD_BE) %>% 
              dplyr::select(HOMESITE_NAME,FIELD_NAME,STATE,COUNTY,PRODUCT,RM,BRAND_NAME,LP,LYLD,YLD) %>%
              
              dplyr::arrange(!!!v_column)
        }
        
        # Wheat, may need to rename trait in mutate
        if (('GYLD_BE' %in% names(zdf0)) && ('TWT_BE' %in% names(zdf0)) && ('MST_BE' %in% names(zdf0))) {
          zdf <- zdf0 %>% 
  
            dplyr::mutate(TWT=TWT_BE,MST=MST_BE,YLD=GYLD_BE) %>% 

            dplyr::select(HOMESITE_NAME, FIELD_NAME,STATE,COUNTY,PRODUCT,RM,BRAND_NAME,TWT,MST,YLD) %>%
            
            dplyr::arrange(!!!v_column)
        }
        
        
        zdf
        
        
    })
    
    is_there_only_one_grower <- reactive ({
        
        ## num_grower<-zdf %>% dplyr::select(GROWER) %>% dplyr::distinct() %>% nrow()
        
        num_grower<-z_data() %>% dplyr::select(HOMESITE_NAME) %>% 
            dplyr::distinct() %>% 
            nrow()
        if (num_grower == 1) {
            return(TRUE)
        } else {
            return(FALSE)
        }
    })
    
    is_there_only_one_brand <- reactive ({
        
        ## num_brand<-zdf %>% dplyr::select(BRAND_NAME) %>% dplyr::distinct() %>% nrow()
        
        num_brand<-z_data() %>% dplyr::select(BRAND_NAME) %>% 
            dplyr::distinct() %>% 
            nrow()
        if (num_brand == 1) {
            return(TRUE)
        } else {
            return(FALSE)
        }
    })
    
    
    output$downloadData <- renderUI({
        req(input$submit_selectedData, is_there_only_one_grower(), is_there_only_one_brand() )
        downloadButton("download_pdf", "Download PDF")
    })
    
    
    output$y <- DT::renderDataTable({
        req(y_data())
        
        # z_data <- inner_join(y_data(),in_df)
        
        DT::datatable(z_data() # y_data(),

        )
        
        
    })
    
    output$y1 <- renderReactable({
        req(y_data())
        reactable(z_data(), selection = "multiple", selectionId = "selected", striped = T, onClick = "select")
    })
    
    
    selectedData <- reactive ({
        z <- z_data()
        z[input$selected, ]
    })
    
    output$y2 <- renderTable({
        selectedData()
    })
    

    output$usage_log <- renderDataTable({
        get_latest(log_file,app_dir)
        log_df <- fread(paste0(app_dir,'/',log_file),colClasses='character',na.strings = c('',NA,'NA'))
        
        sum_df <- inner_join(
            log_df %>% dplyr::filter(is.na(DOWNLOAD)) %>% 
                dplyr::group_by(USER) %>%
                dplyr::arrange(USER,desc(DATE_TIME)) %>% 
                dplyr::mutate(TOTAL_LOGIN=n(),LAST_LOGIN=DATE_TIME,RN=row_number()) %>% 
                dplyr::filter(RN==1) %>% 
                dplyr::select(-c(DATE_TIME,NODE,DOWNLOAD,RN)),
            
            log_df %>% dplyr::filter(! is.na(DOWNLOAD)) %>% 
                dplyr::group_by(USER) %>%
                dplyr::arrange(USER,desc(DATE_TIME)) %>% 
                dplyr::mutate(TOTAL_DOWNLOAD=n(),LAST_DOWNLOAD=DATE_TIME,RN=row_number()) %>% 
                dplyr::filter(RN==1) %>% 
                dplyr::select(-c(DATE_TIME,NODE,DOWNLOAD,RN))
        ) %>% dplyr::filter(!(USER=='nobody')) %>% 
            dplyr::arrange(USER)
        
        
        sum_df 
        
    })
    
    
    
    observeEvent(input$submit_selectedData, {updateTabsetPanel(session,'inTabSet',selected="Output_Data")})
    
    saved_file <- reactive({
        req(z_data())

        
        tmp_f <- paste0('selected_data_',format(Sys.time(), "%Y%m%d%H%M%S"),'_',sample(1000:9000,1))
        tmp_data_file <- file.path(tempdir(), tmp_f)
        
        # fwrite(df1,tmp_data_file,row.names=F,quote=F,sep="\t")
        write.table(z_data(),tmp_data_file,row.names=F,quote=F,sep="\t")
        # write.table(selectedData(),tmp_data_file,row.names=F,quote=F,sep="\t")
        
        get_latest(log_file,app_dir)
        fwrite(data.frame(USER=curUser(),NODE=nodename,DATE_TIME=format(Sys.time(), "%Y%m%d%H%M%S"),DOWNLOAD=tmp_f), paste0(app_dir,'/',log_file),append=T)
        put_latest(log_file,app_dir)
        
        tmp_data_file
    })
    
    
    output$download_pdf <- downloadHandler(
        
      
        filename = function() {
            # paste("data-", Sys.Date(), ".csv", sep="")
            grower_count <- z_data() %>% dplyr::select(HOMESITE_NAME) %>% dplyr::distinct() %>% nrow()
            
            if ( grower_count == 1 ) {
                paste("performance_", gsub("^.*selected_","",saved_file()), ".pdf", sep="")
            } else {
                paste("do_not_distribute_performance_", gsub("^.*selected_","",saved_file()), ".pdf", sep="")
            }
        },
        
        content = function(file) {
            tempReport <- file.path(tempdir(), "report.Rmd")
            file.copy("report1.Rmd", tempReport, overwrite = TRUE)
            
            tempLogo <- file.path(tempdir(), "bayer_logo.png")
            file.copy("bayer_logo.png", tempLogo, overwrite = TRUE)
            
            
            
            # Set up parameters to pass to Rmd document
            params <- list(n = 1 ,x=saved_file())
             rmarkdown::render(tempReport, output_file = file,
                              params = params,
                              envir = new.env(parent = globalenv())
            )
        }
    )
    
    
    
}


shinyApp(ui, server)
