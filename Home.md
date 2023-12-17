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
