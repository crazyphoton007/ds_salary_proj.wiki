server <- function(input, output, session) {
    
    # Helper function to determine the current user
    determineUser <- function() {
        userMonsanto <- tolower(session$user %||% 'nobody')
        userAmazon <- tolower(parseQueryString(session$clientData$url_search)$user %||% 'nobody')
        
        if (userMonsanto != 'nobody') return(userMonsanto)
        if (userAmazon != 'nobody') return(userAmazon)
        return('nobody')
    }
    
    # Reactive value for the current user
    curUser <- reactive({ determineUser() })
    
    # Reactive DataFrame based on user's permission
    allowedToView_df <- reactive({
        global_allowed_user_df %>%
            dplyr::filter(EMAIL == curUser() | USER_ID == curUser() | USER_ID_V == curUser()) %>%
            dplyr::select(-c(USER_ID, USER_ID_V, EMAIL))
    })

    # Display user information
    output$user <- renderText({
        get_latest(log_file, app_dir)
        userLogData <- data.frame(USER = curUser(), NODE = nodename, DATE_TIME = format(Sys.time(), "%Y%m%d%H%M%S"), DOWNLOAD = NA)
        fwrite(userLogData, file.path(app_dir, log_file), append = TRUE)
        put_latest(log_file, app_dir)
        
        paste0("Welcome ", curUser())
    })

    # Render data table based on user's allowed view
    output$x <- renderDT({
        final_choice_data <- allowedToView_df() %>%
            merge(choice_df, by = 'REGION') %>%
            .[, ..choice_column_v] %>%
            unique()

        DT::datatable(final_choice_data, options = list(pageLength = 5))
    }, server = TRUE)

    # Handling selected data
    y_data <- eventReactive(input$submit_selectedData, {
        selected_rows <- input$x_rows_selected %||% input$x_rows_all
        if (is.null(selected_rows)) return(NULL)
        final_choice_df()[selected_rows, ]
    })

    # Additional outputs and server logic...
    # ...

    # The remaining parts of your server function go here
    # ...
}
