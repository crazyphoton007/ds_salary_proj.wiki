```{r fig.height=8, fig.width=20}
grid.arrange(RM_plot(df.rm.d.p) + labs(title = as.character(current_year)),
             RM_plot(df.rm.previous.d.p) + labs(title = as.character(previous_year)), 
             RM_plot(df.rm.five.years.d.p) + labs(title = five_years_range),
             ncol=3)
```

```{r}
RM_table_year(df.rm.d.p, current_year, df.d.p)
RM_table_year(df.rm.previous.d.p, previous_year, df.previous.d.p)
RM_table_year(df.rm.five.years.d.p, five_years_range, df.five.years.d.p)
```