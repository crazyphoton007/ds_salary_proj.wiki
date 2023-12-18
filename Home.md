
curr_year_c <- format(Sys.time(),"%Y")
curr_year <- as.integer(curr_year_c)

top_dir <- here::here()

repo_dir <- '/repos/v_product_performance_report'
file_to_search_for_dir <- 'app.R'

app_dir <- ifelse(file.exists(paste0(top_dir,'/',file_to_search_for_dir)),top_dir,
                  ifelse(file.exists(paste0(top_dir,'/inst/app/',file_to_search_for_dir)),paste0(top_dir,'/inst/app'),
                         ifelse(file.exists(paste0(repo_dir,'/inst/app/',file_to_search_for_dir)),paste0(repo_dir,'/inst/app'),
                                'NOT_SURE_WHERE_IS_APP_DIR')
                  )
)
