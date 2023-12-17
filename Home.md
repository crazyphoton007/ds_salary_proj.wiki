
library(ellipsis)
library(rsconnect)
library(httr)
options(rlib_downstream_check = FALSE)
rsconnect::writeManifest()

library(here)
library(tidyverse) 
library(rlang)
library(stringr)
library(dplyr)
library(tidyr)
library(data.table)

# install.packages("reactable", repos = "https://cran.rstudio.com" )
library(reactable)
library(aws.s3)

library(shiny)
library(DT)



unify_column_name <- function(df, case_option = 'lower', replacement_char = '_') {
  # Validate input dataframe
  if (!is.data.frame(df)) {
    stop("The first argument must be a data frame.")
  }
  
  # Validate case option
  if (!case_option %in% c('lower', 'upper')) {
    stop("The case_option argument must be either 'lower' or 'upper'.")
  }
  
  # Process column names
  processed_names <- names(df)
  processed_names <- if (case_option == 'lower') {
    tolower(processed_names)
  } else {
    toupper(processed_names)
  }
  processed_names <- gsub("[^[:alnum:]]+", replacement_char, processed_names)
  
  # Set processed names to dataframe
  setnames(df, names(df), processed_names)
  
  return(df)
}


get_latest <- function(fileName, app_dir) {
  # Constants for S3 bucket and path
  targetBucket <- 'bay-breeding-np-nadit-635590664227'
  targetPath <- '/applications/R_SHINY/product_performance'
  
  # Construct file paths
  savedObject <- file.path(app_dir, fileName)
  targetObject <- file.path(targetPath, fileName)
  
  # Error handling for S3 object retrieval
  tryCatch({
    h <- head_object(targetObject, bucket = targetBucket)
  }, error = function(e) {
    stop("Failed to retrieve object head from S3: ", e$message)
  })
  
  # Extract last modified timestamp
  last_modified <- unlist(list(attributes(h)[["last-modified"]]))
  
  # Construct path for the timestamp file
  timestampfile <- file.path(app_dir, paste0(fileName, "_last_modified_", ".txt"))
  
  # Read last modified time from the local file
  old_last_modified <- if (file.exists(timestampfile)) {
    readLines(timestampfile)
  } else {
    ''
  }
  
  # Update local file if the timestamp differs
  if (!identical(last_modified, old_last_modified)) {
    tryCatch({
      save_object(targetObject, bucket = targetBucket, file = savedObject)
      write(last_modified, file = timestampfile, ncolumns = 1, append = FALSE, sep = "")
    }, error = function(e) {
      stop("Failed to update local file from S3: ", e$message)
    })
  }
}


put_latest <- function(fileName, app_dir) {
  targetBucket <- 'bay-breeding-np-nadit-635590664227'
  targetPath <- '/applications/R_SHINY/product_performance'
  
  savedObject <- file.path(app_dir, fileName)
  targetObject <- file.path(targetPath, fileName)
  
  last_modified <- as.character(file.info(savedObject)$ctime)
  
  timestampfile <- file.path(app_dir, paste0(fileName, "_last_modified_", ".txt"))
  
  old_last_modified <- if (file.exists(timestampfile)) {
    readLines(timestampfile)
  } else {
    ''
  }
  
  if (!identical(last_modified, old_last_modified)) {
    retryCount <- 0
    uploadStatus <- FALSE
    
    while (retryCount < 5 && !uploadStatus) {
      tryCatch({
        uploadStatus <- put_object(file = savedObject,
                                   object = targetObject,
                                   bucket = targetBucket,
                                   headers = list(`x-amz-server-side-encryption` = 'AES256'))
        if (uploadStatus) {
          write(last_modified, file = timestampfile, ncolumns = 1, append = FALSE, sep = "")
        }
      }, error = function(e) {
        message("Upload attempt ", retryCount + 1, " failed: ", e$message)
      })
      
      retryCount <- retryCount + 1
    }
    
    if (!uploadStatus) {
      stop("Failed to upload after 5 attempts.")
    }
  }
}



# Current year
curr_year_c <- format(Sys.time(), "%Y")
curr_year <- as.integer(curr_year_c)

# Directories
top_dir <- here::here()
repo_dir <- '/repos/v_product_performance_report'
file_to_search_for_dir <- 'app.R'

# Determine the application directory
app_dir <- if (file.exists(file.path(top_dir, file_to_search_for_dir))) {
  top_dir
} else if (file.exists(file.path(top_dir, 'inst', 'app', file_to_search_for_dir))) {
  file.path(top_dir, 'inst', 'app')
} else if (file.exists(file.path(repo_dir, 'inst', 'app', file_to_search_for_dir))) {
  file.path(repo_dir, 'inst', 'app')
} else {
  'NOT_SURE_WHERE_IS_APP_DIR'
}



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




gpp_file_path <- file.path(app_dir, gpp_file)
in_df_0 <- fread(gpp_file_path, na.strings = c('')) %>%
  .[!(product %chin% c('NO-DATA'))] %>%
  .[, `:=`(rm = ifelse(is.na(rm), NA, rm),
           region = ifelse(is.na(region), 'NA', region),
           num_value = v_trait)] %>%
  .[, planting_year := as.character(planting_year)]

# Standardize column names to uppercase
unify_column_name(in_df_0, 'upper')

# Merge with product_trait_df
# Ensure product_trait_df is read and available in the environment
in_df <- merge(in_df_0, product_trait_df, by = c('REGION', 'CROP', 'PRODUCT'), all.x = TRUE)

# Define choice columns
choice_column_v <- c('CROP', 'PLANTING_YEAR', 'SEASON', 'STAGE', 'REGION', 'TRAIT', 'V_TRAIT', 'COUNTRY', 'STATE', 'COUNTY', 'OWNERS', 'HOMESITE_NAME', 'FIELD_NAME', 'RM', 'BRAND_NAME', 'PRODUCT')

# Subset the data
choice_df <- in_df_0[, ..choice_column_v]
setkey(choice_df)
choice_df <- unique(choice_df)

# Default values
default_crop <- 'Corn'
default_region <- 'NA'
default_country <- "United States of America"

# Node name processing
nodename <- gsub("-", "_", Sys.info()[['nodename']])



ui <- fluidPage(
  title = "Prod_Perf",
  
  # Style to hide shiny output errors
  tags$style(type = "text/css",
             ".shiny-output-error { visibility: hidden; }",
             ".shiny-output-error:before { visibility: hidden; }"
  ),
  
  # Tabset Panel
  tabsetPanel(id = 'inTabSet',
              
              # Tab for Data Selection
              tabPanel("Select_Data",
                       textOutput("user"),
                       DT::dataTableOutput("x"),
                       actionButton('submit_selectedData', 'Show selected data')
              ),
              
              # Tab for Displaying Output Data
              tabPanel("Output_Data",
                       DT::dataTableOutput('y'),
                       selectizeInput("st_columns", "Columns to sort by",
                                      choices = c("desc(FIELD_NAME)", "desc(PRODUCT)", "desc(RM)",
                                                  "desc(YLD)", "desc(LYLD)",
                                                  "desc(MST)", "desc(TWT)",
                                                  "FIELD_NAME", "PRODUCT", "RM",
                                                  "LYLD",
                                                  "MST", "TWT", "YLD"), multiple = TRUE),
                       uiOutput("downloadData")
              ),
              
              # Tab for Usage Log
              tabPanel("Usage_Log",
                       DT::dataTableOutput("usage_log")
              ),
              
              # Help Tab
              tabPanel("Help", 
                       includeHTML("helpFile.html")
              )
  )
)




server <- function(input, output, session) {
    
          # Function to get user from session or query
          getUser <- function(source, key) {
            user <- ifelse(is.null(source[[key]]), 'nobody', tolower(source[[key]]))
            print(paste('HERE:', user))
            user
          }
          
          # Monsanto server
          userMonsanto <- reactive({
            getUser(session, 'user')
          })
          
          # Amazon AWS environment
          userAmazon <- reactive({
            query <- parseQueryString(session$clientData$url_search)
            getUser(query, 'user')
          })
          
          # Determine the current user
          curUser <- reactive({
            user <- ifelse(userMonsanto() != 'nobody', userMonsanto(), userAmazon())
            print(paste('HERE:', user))
            user
          })
          
          
    
          # Filter the allowed views for the current user
          allowedToView_df <- reactive({
            thisUser <- curUser()
            
            viewUser <- global_allowed_user_df %>%
              dplyr::filter(EMAIL == thisUser | USER_ID == thisUser | USER_ID_V == thisUser) %>%
              dplyr::select(-c(USER_ID, USER_ID_V, EMAIL))
            
            return(viewUser)
          })
          
          # Log and display current user information
          output$user <- renderText({
            # Log current user activity
            logEntry <- data.frame(
              USER = curUser(),
              NODE = nodename,
              DATE_TIME = format(Sys.time(), "%Y%m%d%H%M%S"),
              DOWNLOAD = NA
            )
            
            
            logFilePath <- paste0(app_dir, '/', log_file)
            fwrite(logEntry, logFilePath, append = TRUE)
            
            # Update and retrieve the latest log information
            get_latest(log_file, app_dir)
            put_latest(log_file, app_dir)
            
            # Display welcome message
            paste0("welcome ", curUser())
          })
    
    
          
          # Create a final choice dataframe based on user permissions
          final_choice_df <- reactive({
            user_df <- allowedToView_df()
            
            f_choice_df_0 <- merge(choice_df, user_df, by = 'REGION')[, ..choice_column_v]
            setkey(f_choice_df_0)
            f_choice_df <- unique(f_choice_df_0)
            
            f_choice_df
          })
          
          # Render a datatable based on the final choice dataframe
          output$x <- renderDT({
            if (1 == 1) {  # This condition seems to be a placeholder. Consider revising it for actual use.
              ff_choice_df <- final_choice_df()
              ff_choice_df[, SEASON := factor(SEASON, levels = sort(unique(SEASON), decreasing = TRUE))]
              
              DT::datatable(
                ff_choice_df,
                filter = list(position = 'top', clear = FALSE),
                options = list(
                  pageLength = 5,
                  searchCols = list(
                    NULL,
                    list(search = default_crop),
                    list(search = curr_year_c),
                    NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL
                  )
                )
              )
            }
          }, server = TRUE)
          
          # Reactive event for button press to update data
          y_data <- eventReactive(input$submit_selectedData, {
            this_choice_df <- final_choice_df()
            
            if (!is.null(input$x_rows_selected)) {
              this_choice_df[input$x_rows_selected, ]
            } else if (!is.null(input$x_rows_all)) {
              this_choice_df[input$x_rows_all, ]
            } else {
              return(NULL)
            }
          })
          
    

    
          # Reactive expression to parse selected columns
          st_column <- reactive({
            input$st_columns %>% 
              str_replace_all(",", ";") %>% 
              rlang::parse_exprs()
          })
          
          # Reactive expression to process and reshape data
          z_data_0 <- reactive({
            y <- y_data()[, SEASON := as.character(SEASON)]
            setkey(y)
            setkey(in_df)
            
            selected_crop <- y$CROP[1]
            
            # Merge and process data
            df0 <- merge(y, in_df)[, .(HOMESITE_NAME, FIELD_NAME, STATE, COUNTY, TRAIT, PRODUCT, RM, V_TRAIT, BRAND_NAME)][,
                                                                                                                           .(ENTRY_MEAN1 = round(mean(V_TRAIT, na.rm = TRUE), 2), IDX = 1:.N),
                                                                                                                           by = .(HOMESITE_NAME, FIELD_NAME, STATE, COUNTY, TRAIT, PRODUCT, BRAND_NAME)
                                                                                                                           ][IDX == 1][order(HOMESITE_NAME, FIELD_NAME, STATE, COUNTY, RM, PRODUCT, BRAND_NAME, -TRAIT)]
            
            df <- dcast(df0, HOMESITE_NAME + FIELD_NAME + STATE + COUNTY + PRODUCT + RM + BRAND_NAME ~ TRAIT, value.var = 'V_TRAIT')
            
            # Conditional column addition based on the selected crop
            requiredColumns <- switch(selected_crop,
                                      'Corn' = c('GYLD_BE', 'MST_BE', 'TWT_BE'),
                                      'Soybeans' = c('GYLD_BE', 'MST_BE', 'TWT_BE'),
                                      'Cotton' = c('LP', 'LYLD_BE', 'SDCYLD_BE'),
                                      'Wheat' = c('GYLD_BE', 'MST_BE', 'TWT_BE'),
                                      'OSR-Canola' = c('GYLD_BE', 'MST_BE', 'TWT_BE')
            )
            
            for (col in requiredColumns) {
              if (!col %in% names(df) || (col == 'MST_BE' && selected_crop == 'Wheat' && 'MST' %in% names(df))) {
                df[, (col) := ifelse(col == 'MST_BE' && selected_crop == 'Wheat', MST, NA)]
              }
            }
            
            df
          })
          
          
          
    
          # Reactive expression for column selection
          st_column <- reactive({
            input$st_columns %>% 
              str_replace_all(",", ";") %>% 
              rlang::parse_exprs()
          })
          
          # Reactive expression to process and reshape data based on crop type
          z_data <- reactive({
            v_column <- st_column()
            zdf0 <- z_data_0()
            
            # Processing based on crop type
            if ('Cotton' %in% unique(zdf0$CROP)) {
              zdf <- zdf0 %>%
                dplyr::mutate(LYLD = LYLD_BE, YLD = SDCYLD_BE) %>%
                dplyr::select(HOMESITE_NAME, FIELD_NAME, STATE, COUNTY, PRODUCT, RM, BRAND_NAME, LP, LYLD, YLD) %>%
                dplyr::arrange(!!!v_column)
            } else if ('Wheat' %in% unique(zdf0$CROP)) {
              zdf <- zdf0 %>%
                dplyr::mutate(TWT = TWT_BE, MST = MST_BE, YLD = GYLD_BE) %>%
                dplyr::select(HOMESITE_NAME, FIELD_NAME, STATE, COUNTY, PRODUCT, RM, BRAND_NAME, TWT, MST, YLD) %>%
                dplyr::arrange(!!!v_column)
            }
            
            zdf
          })
          
          # Reactive expressions for checking single grower or brand
          is_there_only_one_grower <- reactive({
            nrow(z_data() %>% dplyr::distinct(HOMESITE_NAME)) == 1
          })
          
          is_there_only_one_brand <- reactive({
            nrow(z_data() %>% dplyr::distinct(BRAND_NAME)) == 1
          })
          
          # Render UI elements and data tables
          output$downloadData <- renderUI({
            req(input$submit_selectedData, is_there_only_one_grower(), is_there_only_one_brand())
            downloadButton("download_pdf", "Download PDF")
          })
          
          output$y <- DT::renderDataTable({
            req(y_data())
            DT::datatable(z_data())
          })
          
          output$y1 <- renderReactable({
            req(y_data())
            reactable(z_data(), selection = "multiple", selectionId = "selected", striped = TRUE, onClick = "select")
          })
          
          selectedData <- reactive({
            z <- z_data()
            z[input$selected, ]
          })
          
          output$y2 <- renderTable({
            selectedData()
          })
          
          # Render usage log data table
          output$usage_log <- renderDataTable({
            get_latest(log_file, app_dir)
            log_df <- fread(paste0(app_dir, '/', log_file), colClasses = 'character', na.strings = c('', NA, 'NA'))
            
            sum_df <- inner_join(
              log_df %>% dplyr::filter(is.na(DOWNLOAD)) %>%
                dplyr::group_by(USER) %>%
                dplyr::arrange(USER, desc(DATE_TIME)) %>%
                dplyr::mutate(TOTAL_LOGIN = n(), LAST_LOGIN = DATE_TIME, RN = row_number()) %>%
                dplyr::filter(RN == 1) %>%
                dplyr::select(-c(DATE_TIME, NODE, DOWNLOAD, RN)),
              
              log_df %>% dplyr::filter(!is.na(DOWNLOAD)) %>%
                dplyr::group_by(USER) %>%
                dplyr::arrange(USER, desc(DATE_TIME)) %>%
                dplyr::mutate(TOTAL_DOWNLOAD = n(), LAST_DOWNLOAD = DATE_TIME, RN = row_number()) %>%
                dplyr::filter(RN == 1) %>%
                dplyr::select(-c(DATE_TIME, NODE, DOWNLOAD, RN))
            ) %>% 
              dplyr::filter(!(USER == 'nobody')) %>%
              dplyr::arrange(USER)
            
            sum_df 
          })
          
          # Observe event for updating the tabset panel
          observeEvent(input$submit_selectedData, {
            updateTabsetPanel(session, 'inTabSet', selected = "Output_Data")
          })
          
          # Reactive expression for saving a file
          saved_file <- reactive({
            req(z_data())
            
            tmp_f <- paste0('selected_data_', format(Sys.time(), "%Y%m%d%H%M%S"), '_', sample(1000:9000, 1))
            tmp_data_file <- file.path(tempdir(), tmp_f)
            
            write.table(z_data(), tmp_data_file, row.names = FALSE, quote = FALSE, sep = "\t")
            
            get_latest(log_file, app_dir)
            fwrite(data.frame(USER = curUser(), NODE = nodename, DATE_TIME = format(Sys.time(), "%Y%m%d%H%M%S"), DOWNLOAD = tmp_f), paste0(app_dir, '/', log_file), append = TRUE)
            put_latest(log_file, app_dir)
            
            tmp_data_file
          })
          
          # Download handler for PDF files
          output$download_pdf <- downloadHandler(
            filename = function() {
              grower_count <- z_data() %>% dplyr::select(HOMESITE_NAME) %>% dplyr::distinct() %>% nrow()
              if (grower_count == 1) {
                paste("performance_", gsub("^.*selected_", "", saved_file()), ".pdf", sep = "")
              } else {
                paste("do_not_distribute_performance_", gsub("^.*selected_", "", saved_file()), ".pdf", sep = "")
              }
            },
            content = function(file) {
              tempReport <- file.path(tempdir(), "report.Rmd")
              file.copy("report1.Rmd", tempReport, overwrite = TRUE)
              
              tempLogo <- file.path(tempdir(), "bayer_logo.png")
              file.copy("bayer_logo.png", tempLogo, overwrite = TRUE)
              
              # Set up parameters to pass to Rmd document
              params <- list(n = 1, x = saved_file())
              rmarkdown::render(tempReport, output_file = file,
                                params = params,
                                envir = new.env(parent = globalenv()))
            }
          )
          
}


shinyApp(ui, server)
