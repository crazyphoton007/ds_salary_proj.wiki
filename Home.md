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
    
CWID,REGION,COUNTRY,EMAIL,NAME,POSITION
dddumi,EU,Romania,doru.dumitru@bayer.com,Doru Dumitru,TOM
zzyin,LA,USA,zhi.yin@bayer.com,ZHI YIN,NABD
dmnikla,NA,USA,derek.niklasen@bayer.com,DEREK NIKLASEN,Agronomic Research Specialist
GKTDA,NA,USA,adam.millikin@bayer.com, ADAM MILLIKIN, NA Breeding Field Testing
ejkng,EU, Romania,vikasdeep.shukla.ext@bayer.com,VIKAS SHUKLA,TOM