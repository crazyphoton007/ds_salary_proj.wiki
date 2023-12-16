# Function to standardize column names of a dataframe
# df: dataframe whose column names are to be standardized
# case_option: 'lower' for lowercase, 'upper' for uppercase column names
# replacement_char: character to replace non-alphanumeric characters in column names
unify_column_names <- function(df, case_option = 'lower', replacement_char = '_') {
    # Ensure the case_option is valid
    if (!case_option %in% c('lower', 'upper')) {
        stop("case_option must be 'lower' or 'upper'")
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
