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
