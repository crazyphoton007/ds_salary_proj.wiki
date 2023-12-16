ui <- fluidPage(title="Prod_Perf",
                
                tags$style(type="text/css",
                           ".shiny-output-error { visibility: hidden; }",
                           ".shiny-output-error:before { visibility: hidden; }"
                ),
                
                
                tabsetPanel(id='inTabSet',
                            tabPanel("Select_Data",
                                     textOutput("user"),
                                     DT::dataTableOutput("x"),
                                     actionButton('submit_selectedData', 'Show selected data')
                            ),
                            tabPanel("Output_Data",
                                     DT::dataTableOutput('y'),
                                     # reactableOutput("y1"),
                                     #verbatimTextOutput("selected"),
                                     # reactableOutput("table1")
                                     #tableOutput("y2"),
                                     
                                     # textInput("sort_columns","Columns to sort by","GROWER,LOCID,STATE,COUNTY,PRODUCT,RM,REP,MST_BE,TWT_BE,desc(YLD_BE)"),
                                     # textInput("sort_columns","Columns to sort by","desc(YLD_BE),MST_BE,TWT_BE,PRODUCT,RM"),
                                     selectizeInput("st_columns","Columns to sort by",c("desc(FIELD_NAME)","desc(PRODUCT)","desc(RM)",
                                                                                        "desc(YLD)","desc(LYLD)",
                                                                                        "desc(MST)","desc(TWT)",
                                                                                        "FIELD_NAME","PRODUCT","RM",
                                                                                        "LYLD",
                                                                                        "MST","TWT","YLD"),multiple=TRUE),
                                     #textInput("min_rep","Minimum rep","1"),
                                     # textOutput("ss_column"),
                                     # downloadButton("download_pdf", "Download PDF"),
                                     uiOutput("downloadData") #,
                                     # downloadButton("download_csv", "Download CSV")
                            ),
                            # tabPanel("Explore_Product",
                            #          DT::dataTableOutput('z') #,
                            #          # downloadButton("download_pdf", "Generate PDF")
                            # )
                            tabPanel("Usage_Log",
                                     DT::dataTableOutput("usage_log")
                            ),
                            tabPanel("Help", 
                                     # mainPanel((""),
                                     includeHTML("helpFile.html")
                                     # ) 
                                     
                            )
                )
)

