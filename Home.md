<html>
<body>
<!--StartFragment-->
# Create the bar plot > p <- ggplot(df, aes(x = RM, y = Yield, fill = Category)) + +   geom_bar(stat = "identity", position = position_dodge(width = 0.95)) + +   scale_fill_manual(values = category_colors) + +   labs(title = "95 RM to 120 RM Pipeline Performance Advantage vs. Elite Internal Checks", +        y = "Yield (YLD_BE [bu/ac])", +        fill = "Category") + +   theme_minimal() + +   theme( +     legend.position = "bottom", +     axis.text.x = element_text(size = 12), +     plot.margin = margin(t = 1, b = 1, l = 1, r = 1, unit = "lines"), +     panel.grid.major.x = element_blank(), +     panel.grid.minor.x = element_blank(), +     panel.background = element_rect(fill = "#00000080", colour = NA), # Semi-transparent panel background +     plot.background = element_rect(fill = "#00000080", colour = NA)   # Semi-transparent plot background +   ) Error in `ggplot()`: !   You're passing a function as global data.   Have you misspelled the `data` argument in `ggplot()` Run `rlang::last_error()` to see where the error occurred.
--
 
> | >
>

<!--EndFragment-->
</body>
</html>