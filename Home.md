# three years plot title
y.overall = ggtitle("2019-2023 Average Yield Advantage \n by Product RM Group")
y.previous = ggtitle("2022 Yield Advantage \n by Product RM Group")
y = ggtitle("2023 Yield Advantage \n by Product RM Group")
 
df_SR_name <- data.frame("REGION_NAME" = c("South & East Coast","Central Plains","Eastern Corn Belt","Illinois","Midwest","MN/WI","Northern Plains","West"), 
                        "SR_Name" = c("S&E_Coast","C_Plain","E_Belt","IL","Midwest","MN/WI","N_Plain","West"))
# plot for sales region
SReg_plot = function(dataframe, ymin = y_axis_min, ymax = y_axis_max, shift = y_label_shift){
dataframe <- merge(df_SR_name,dataframe, by = "REGION_NAME")
dataframe <- subset(dataframe,select = -c(REGION_NAME))
p1<-  ggplot(dataframe, aes(y=yld_adv_sls, x=SR_Name, fill=comp_grp,label = round(yld_adv_sls, 1)))+
      geom_bar( stat="identity", position = "dodge",width = 0.9, color = "black") +   
      coord_cartesian(ylim = c(ymin, ymax)) + 
      geom_text(aes(x = SR_Name, y = if_else(yld_adv_sls>0,yld_adv_sls+shift, yld_adv_sls-shift)),
      #if_else(yld_adv_sls>0,yld_adv_sls+((max(yld_adv_sls)-min(yld_adv_sls))/20),
                                                 #((max(yld_adv_sls)-min(yld_adv_sls))/20))), 
      position = position_dodge(width = 1), size = 7, color = "black")+
      scale_fill_manual(name="Comparision Group", 
      labels=c("1"="11-25","2"="26-50","3"="51-100","4"="101 and up"),
      values=c("1"= "#C5DDEC", "2"="#81CFEB",      
                        "3"="#3E6AE1","4"= "#3100F5"))+
      ylab("Yield Advantage(bu/acre)")+
      geom_hline(yintercept=0) +
      ggtitle("Yield Advantage by Sales Region")+
      theme_bw()+
    # scale_y_continuous(minor_breaks = seq(0,3, 0.25), breaks = seq(0, 3, 0.5))+
      theme(strip.text.x = element_text(size = 5, face="bold",color= "blue3"),
            legend.position = ("none"),
            axis.title.x=element_blank(), 
            axis.text.x=element_text(angle = 60 , size = 20,face = "bold",vjust = 0.5),
            plot.title = element_text(size=30, face="bold", color= "royalblue3" , hjust = 0.5),
            plot.margin=unit(c(1,1,1,1), "cm"),
            panel.margin=unit(c(.5,.5,.5,.5), "cm"),
            plot.background = element_rect(colour = "black",size =1),
            axis.text.y=element_text(size=20, face = "bold"),
            axis.title.y=element_text(size=25),
            panel.grid.major.x = element_blank(),
            panel.grid = element_line(colour ="gray",linetype = 2,size = 0.1))
return(p1)
}