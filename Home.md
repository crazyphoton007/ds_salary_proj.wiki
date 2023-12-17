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
