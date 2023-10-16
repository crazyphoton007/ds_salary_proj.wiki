> data_wider <- data %>%
+   dplyr::select(MARKET, STAGE, yield_delta_mean) %>%
+   pivot_wider(names_from = MARKET, values_from = yield_delta_mean)
Error in `dplyr::select()`:
! Can't subset columns that don't exist.
✖ Column `yield_delta_mean` doesn't exist.
Run `rlang::last_error()` to see where the error occurred.