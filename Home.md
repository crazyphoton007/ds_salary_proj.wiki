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
