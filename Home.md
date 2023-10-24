For USA

```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot5 <- generate_breeding_yield_advantage_by_productRM(df.gad5) + ggtitle("Soybean MS Tech Product Performance vs Pioneer ENLIST E3")
print(gnad_plot5)
```

For Canada

```{r fig.height=5,fig.width=6,fig.align="center" }
gnad_plot5 <- generate_breeding_yield_advantage_by_productRM(df.gad5) + ggtitle("Soybean XtendFlex Product Performance vs Pioneer Xtend")
print(gnad_plot5)
```