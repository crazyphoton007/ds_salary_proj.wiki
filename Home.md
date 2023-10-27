
Quitting from lines 749-752 (Integrated_Dynamic_Soybean_Commercial_Report.Rmd) 
Error in arrangeGrob(...) : object 'ym' not found


region_rm_age_plots(df_current_year = summary_tables_asgrow_pioneer_rrxtendFlex_enlist, df_previous_year = summary_tables_asgrow_pioneer_rrxtendFlex_enlist_previous, years_display = 2, nrows = 3, ncols = 2)


region_rm_age_plots <- function(df_current_year, df_previous_year = NULL, df_three_years = NULL, current_year_region_title = y, previous_year_region_title = y.previous, three_years_region_title = y.three.years,current_year_rm_title = ym, previous_year_rm_title = ym.previous, three_years_rm_title = ym.three.years, ncols = 2, nrows = 3, years_display = 2) {
  if (years_display == 3) {
    grid.arrange(
    sls_plot(df_current_year$region) + current_year_region_title,
    sls_plot(df_previous_year$region) + previous_year_region_title,
    sls_plot(df_three_years$region) + three_years_region_title + theme(plot.title = element_text(size = 25, face = "bold")),
    mat_plot(df_current_year$RM) + current_year_rm_title,
    mat_plot(df_previous_year$RM) + previous_year_rm_title,
    mat_plot(df_three_years$RM) + three_years_rm_title + theme(plot.title = element_text(size = 25, face = "bold")),
    age_plot(df_current_year$age),
    nrow = nrows,
    ncol = ncols
  )
  } else if (years_display == 2) {
    grid.arrange(
    sls_plot(df_current_year$region) + current_year_region_title,
    sls_plot(df_previous_year$region) + previous_year_region_title,
    mat_plot(df_current_year$RM) + current_year_rm_title,
    mat_plot(df_previous_year$RM) + previous_year_rm_title,
    age_plot(df_current_year$age),
    nrow = nrows,
    ncol = ncols
  )
  } else if (years_display == 1) {
    grid.arrange(
      sls_plot(df_current_year$region) + current_year_region_title,
      mat_plot(df_current_year$RM) + current_year_rm_title,
      age_plot(df_current_year$age),
      nrow = nrows,
      ncol = ncols
    )
  } else {
    stop("years_display must in 1 or 2 or 3")
  }
  
}