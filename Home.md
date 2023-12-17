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
