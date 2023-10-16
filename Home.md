ggplot(data = data,

          aes(STAGE, win_rate, label = win_rate, fill = PROTECTION)) + 

     geom_bar(stat = "identity", position = "dodge") +

     geom_text(aes(x = STAGE, y = if_else(win_rate >= 0, win_rate + label_shift, win_rate - label_shift), label=win_rate),

               position = position_dodge(width = 1), size = 3, color = "black") +

     coord_cartesian(ylim = ylim) + 

     scale_fill_manual(name = "",

                   #values=c("CONV" = "#FF8C00", "Above/Below" = "#6495ED", "Above" = "#A0522D")) + 

        values=c("CONV" = "#FFBD33", "Above+Below" = "#33DBFF", "Above" = "#BD33FF")) +

     facet_grid(~MARKET + CROP_TRAIT_TYPE_C, ncol = facet_ncol, drop = F) +

     labs(y = "",

          x = "") + 

     theme(

       legend.position = ("bottom")

     )