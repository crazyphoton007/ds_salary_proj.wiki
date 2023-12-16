unify_column_names <- function(df, case_option = 'lower', replacement_char = '_') {
    # Validate inputs
    if (!is.data.frame(df)) {
        stop("Input must be a data frame.")
    }
    if (!case_option %in% c('lower', 'upper')) {
        stop("case_option must be 'lower' or 'upper'.")
    }

    # Convert column names to the specified case
    new_names <- if (case_option == 'lower') {
        tolower(names(df))
    } else {
        toupper(names(df))
    }

    # Replace non-alphanumeric characters
    new_names <- gsub("[^[:alnum:]]+", replacement_char, new_names)

    # Set the new names
    setnames(df, names(df), new_names)

    return(df)
}
