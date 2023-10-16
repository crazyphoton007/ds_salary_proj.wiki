> # Reshaping the data for the heatmap
> data_wider <- data %>%
+   dplyr::select(MARKET, STAGE, win_rate) %>%
+   pivot_wider(names_from = MARKET, values_from = win_rate)
Warning message:
Values from `win_rate` are not uniquely identified; output will contain list-cols.
* Use `values_fn = list` to suppress this warning.
* Use `values_fn = {summary_fun}` to summarise duplicates.
* Use the following dplyr code to identify duplicates.
  {data} %>%
    dplyr::group_by(STAGE, MARKET) %>%
    dplyr::summarise(n = dplyr::n(), .groups = "drop") %>%
    dplyr::filter(n > 1L) 
> 
> # Plotting the heatmap
> p <- ggplot(data_wider, aes(x = reorder(STAGE, -as.numeric(STAGE)))) +
+   geom_tile(aes(y = RM115, fill = RM115), width = 0.95, height = 0.5) +
+   geom_tile(aes(y = RM110, fill = RM110), width = 0.95, height = 0.5) +
+   geom_tile(aes(y = R100, fill = R100), width = 0.95, height = 0.5) +
+   geom_tile(aes(y = R105, fill = R105), width = 0.95, height = 0.5) +
+   scale_fill_gradient(low = "yellow", high = "green") +
+   theme_minimal() +
+   labs(x = NULL, y = NULL) +
+   theme(
+     axis.text.x = element_text(angle = 90, hjust = 1),
+     panel.grid.major = element_blank(),
+     panel.grid.minor = element_blank(),
+     panel.border = element_blank(),
+     panel.background = element_blank()
+   ) +
+   scale_y_continuous(breaks = NULL)
> 
> print(p)
Error in FUN(X[[i]], ...) : object 'R100' not found
In addition: Warning messages:
1: In tapply(X = X, INDEX = x, FUN = FUN, ...) :
  NAs introduced by coercion
2: In tapply(X = X, INDEX = x, FUN = FUN, ...) :
  NAs introduced by coercion
3: In tapply(X = X, INDEX = x, FUN = FUN, ...) :
  NAs introduced by coercion