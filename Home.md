```{r fig.height=5,fig.width=6,fig.align="center" }
plot_title <- if (params$country == "usa") {
    "Soybean MS Tech Product Performance vs Pioneer ENLIST E3"
} else {
    "Soybean XtendFlex Product Performance vs Pioneer Xtend"
}

gnad_plot5 <- generate_breeding_yield_advantage_by_productRM(df.gad5) + ggtitle(plot_title)
print(gnad_plot5)
