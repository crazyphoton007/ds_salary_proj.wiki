# Standardize column names in a dataframe
unify_column_name <- function(df, case = 'lower', replacement = '_') {
    col_names <- names(df)
    col_names <- ifelse(case == 'lower', tolower(col_names), toupper(col_names))
    col_names <- gsub("[^[:alnum:]]+", replacement, col_names)
    setnames(df, names(df), col_names)
}

# Add other utility functions here...
