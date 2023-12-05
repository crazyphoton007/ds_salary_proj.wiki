Quitting from lines 785-832 (dynamic_short.Rmd) 
Error in `kable_dt[, i]`:
! Can't subset columns past the end.
i Location 5 doesn't exist.
i There are only 4 columns.
Backtrace:
 1. kable_output %>% column_spec(2, width = "2cm") %>% ...
 2. kableExtra::collapse_rows(., columns = 3:5, valign = "top")
 3. kableExtra:::collapse_rows_html(...)
 4. kableExtra:::collapse_row_matrix(kable_dt, columns, target = target)
 9. tibble:::`[.tbl_df`(kable_dt, , i)