###################
unify_column_name <- function(df,u_or_l='l',replacement_of_non_alnum='_') {
    setnames(df,names(df),gsub("[^[:alnum:]]+",
                               replacement_of_non_alnum,
                               switch(u_or_l,'l'=tolower(names(df)),'u'=toupper(names(df))
                               )
    )
    )
}

# get_bucket('bay-breeding-np-nadit-635590664227',
# "AWS_ACCESS_KEY_ID" = Sys.getenv("AKIAZH7BH4ARUALNKQC5"),
# "AWS_SECRET_ACCESS_KEY" = Sys.getenv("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"))

get_latest <- function (fileName,app_dir) {
    
    targetBucket<-'bay-breeding-np-nadit-635590664227'
    targetPath <- '/applications/R_SHINY/product_performance'
    
    
    savedObject <- paste0(app_dir,'/',fileName)
    targetObject <- paste0(targetPath,'/',fileName)
    h<-head_object(targetObject, bucket = targetBucket)
    
    
    last_modified <- unlist(list(attributes(h)[["last-modified"]]))
    
    timestampfile <-paste0(app_dir,'/',fileName,"_last_modified_",".txt")
    
    if(file.exists(timestampfile)) {
        old_last_modified<-readLines(timestampfile)
    } else {
        old_last_modified<-''
    }
    
    if (! identical(last_modified,old_last_modified) ) {
       
        downloadedFile<-save_object(targetObject, bucket = targetBucket, file = savedObject)
        write(last_modified,file=timestampfile,ncolumns=1,append=FALSE,sep="")
    }
}


put_latest <- function (fileName,app_dir) {
  
    targetBucket<-'bay-breeding-np-nadit-635590664227'
    targetPath <- '/applications/R_SHINY/product_performance'
    
    savedObject <- paste0(app_dir,'/',fileName)
    targetObject <- paste0(targetPath,'/',fileName)

    last_modified <- as.character(file.info(savedObject)$ctime)
    
    timestampfile <-paste0(app_dir,'/',fileName,"_last_modified_",".txt")
    
    if(file.exists(timestampfile)) {
        old_last_modified<-readLines(timestampfile)
    } else {
        old_last_modified<-''
    }
    
    if (! identical(last_modified,old_last_modified) ) {
        
        # put file to s3
        retryCount<-0
        uploadStatus<-FALSE
        
        while ( retryCount < 5 & uploadStatus==FALSE) {
            uploadStatus<-put_object(file = savedObject,
                                     object = targetObject,
                                     bucket = targetBucket,
                                     headers = list(`x-amz-server-side-encryption` = 'AES256'))
            
            retryCount<-retryCount+1
            write(last_modified,file=timestampfile,ncolumns=1,append=FALSE,sep="")
        }
    }
    
    if (uploadStatus == FALSE) {
        print(paste0("Upload problem"))
    }
}


curr_year_c <- format(Sys.time(),"%Y")
curr_year <- as.integer(curr_year_c)

top_dir <- here::here()

repo_dir <- '/repos/v_product_performance_report'
file_to_search_for_dir <- 'app.R'

app_dir <- ifelse(file.exists(paste0(top_dir,'/',file_to_search_for_dir)),top_dir,
                  ifelse(file.exists(paste0(top_dir,'/inst/app/',file_to_search_for_dir)),paste0(top_dir,'/inst/app'),
                         ifelse(file.exists(paste0(repo_dir,'/inst/app/',file_to_search_for_dir)),paste0(repo_dir,'/inst/app'),
                                'NOT_SURE_WHERE_IS_APP_DIR')
                  )
)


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


nodename <- gsub("-","_",Sys.info()[['nodename']])




ui <- fluidPage(title="Prod_Perf",
                
                tags$style(type="text/css",
                           ".shiny-output-error { visibility: hidden; }",
                           ".shiny-output-error:before { visibility: hidden; }"
                ),
                
                
                tabsetPanel(id='inTabSet',
                            tabPanel("Select_Data",
                                     textOutput("user"),
                                     DT::dataTableOutput("x"),
                                     actionButton('submit_selectedData', 'Show selected data')
                            ),
                            tabPanel("Output_Data",
                                     DT::dataTableOutput('y'),
                                     # reactableOutput("y1"),
                                     #verbatimTextOutput("selected"),
                                     # reactableOutput("table1")
                                     #tableOutput("y2"),
                                     
                                     # textInput("sort_columns","Columns to sort by","GROWER,LOCID,STATE,COUNTY,PRODUCT,RM,REP,MST_BE,TWT_BE,desc(YLD_BE)"),
                                     # textInput("sort_columns","Columns to sort by","desc(YLD_BE),MST_BE,TWT_BE,PRODUCT,RM"),
                                     selectizeInput("st_columns","Columns to sort by",c("desc(FIELD_NAME)","desc(PRODUCT)","desc(RM)",
                                                                                        "desc(YLD)","desc(LYLD)",
                                                                                        "desc(MST)","desc(TWT)",
                                                                                        "FIELD_NAME","PRODUCT","RM",
                                                                                        "LYLD",
                                                                                        "MST","TWT","YLD"),multiple=TRUE),
                                     #textInput("min_rep","Minimum rep","1"),
                                     # textOutput("ss_column"),
                                     # downloadButton("download_pdf", "Download PDF"),
                                     uiOutput("downloadData") #,
                                     # downloadButton("download_csv", "Download CSV")
                            ),
                            # tabPanel("Explore_Product",
                            #          DT::dataTableOutput('z') #,
                            #          # downloadButton("download_pdf", "Generate PDF")
                            # )
                            tabPanel("Usage_Log",
                                     DT::dataTableOutput("usage_log")
                            ),
                            tabPanel("Help", 
                                     # mainPanel((""),
                                     includeHTML("helpFile.html")
                                     # ) 
                                     
                            )
                )
)