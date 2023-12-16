# Function to find the application directory
find_app_dir <- function(top_dir, repo_dir, file_to_search) {
    possible_dirs <- c(top_dir,
                       file.path(top_dir, 'inst', 'app'),
                       file.path(repo_dir, 'inst', 'app'))
    
    for (dir in possible_dirs) {
        if (file.exists(file.path(dir, file_to_search))) {
            return(dir)
        }
    }

    stop("Application directory not found.")
}

# Current year
curr_year <- as.integer(format(Sys.time(), "%Y"))

# Define directories
top_dir <- here::here()
repo_dir <- '/repos/v_product_performance_report'
file_to_search_for_dir <- 'app.R'

# Find the application directory
app_dir <- find_app_dir(top_dir, repo_dir, file_to_search_for_dir)
