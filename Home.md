data = read.csv("data.csv")
> ggplot(data = data,
+        aes(STAGE, yield_delta_mean, label = round(yield_delta_mean, 1), fill = CROP_TRAIT_TYPE_C)) + 
+   geom_bar(stat = "identity", position = "dodge") +
+   geom_text(aes(x = STAGE, y = if_else(yield_delta_mean >= 0, yield_delta_mean + label_shift, yield_delta_mean - label_shift)),
+             position = position_dodge(width = 1), size = 3, color = "black") +
+   coord_cartesian(ylim = ylim) +
+   # scale_fill_manual(name = "",
+   #                   values=c("Short" = "#149A40", "Tall "= "#81CFEB")) + 
+   scale_fill_manual(name="", 
+                     labels=c("Short"="Short Checks","Tall"="Tall Checks"),
+                     values=c("Short" = "#009900","Tall"= "#99FF66"))+
+   ylab("YLD Delta")+
+   facet_wrap(~ MARKET, ncol = facet_ncol, drop = F) +
+   labs(y = "",
+        x = "") + 
+   theme(
+     legend.position = ("bottom")
+   )
Error in sanitise_dim(ncol) : object 'facet_ncol' not found