Error in `check_join_vars()`:
! Join columns must be present in data.
✖ Problem with `PRODUCT_STAGE_H`.
Backtrace:
 1. global rm_winrate_protection_barplot(...)
 3. dplyr:::left_join.data.frame(...)
 4. dplyr:::join_mutate(...)
 5. dplyr:::join_cols(...)
 6. dplyr:::standardise_join_by(by, x_names = x_names, y_names = y_names)
 7. dplyr:::check_join_vars(by$x, x_names)
Error in check_join_vars(by$x, x_names) :