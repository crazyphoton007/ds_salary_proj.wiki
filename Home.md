unify_column_names <- function(df, case_option = 'lower', replacement_char = '_') {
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
