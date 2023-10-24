```{r fig.height=5,fig.width=6,fig.align="center" }
# Check the country parameter to determine the plot title
if (params$country == "usa") {
  plot_title <- "Soybean All Traits Product Performance vs All Competitors' Similar Traits"
} else if (params$country == "canada") {
  plot_title <- "Soybean All Traits Product Performance vs All Competitors' Similar Traits"
}

gnad_plot2 <- generate_breeding_yield_advantage_by_productRM(df.gad2) + ggtitle(plot_title)
print(gnad_plot2)
