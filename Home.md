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
        
        dt <- DT::datatable(

            ff_choice_df[,SEASON:=factor(ff_choice_df$SEASON,levels=sort(unique(ff_choice_df$SEASON),decreasing=T))

                           ],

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
    