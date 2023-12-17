
ui <- fluidPage(
  title = "Prod_Perf",
  
  # Style to hide shiny output errors
  tags$style(type = "text/css",
             ".shiny-output-error { visibility: hidden; }",
             ".shiny-output-error:before { visibility: hidden; }"
  ),
  
  # Tabset Panel
  tabsetPanel(id = 'inTabSet',
              
              # Tab for Data Selection
              tabPanel("Select_Data",
                       textOutput("user"),
                       DT::dataTableOutput("x"),
                       actionButton('submit_selectedData', 'Show selected data')
              ),
              
              # Tab for Displaying Output Data
              tabPanel("Output_Data",
                       DT::dataTableOutput('y'),
                       selectizeInput("st_columns", "Columns to sort by",
                                      choices = c("desc(FIELD_NAME)", "desc(PRODUCT)", "desc(RM)",
                                                  "desc(YLD)", "desc(LYLD)",
                                                  "desc(MST)", "desc(TWT)",
                                                  "FIELD_NAME", "PRODUCT", "RM",
                                                  "LYLD",
                                                  "MST", "TWT", "YLD"), multiple = TRUE),
                       uiOutput("downloadData")
              ),
              
              # Tab for Usage Log
              tabPanel("Usage_Log",
                       DT::dataTableOutput("usage_log")
              ),
              
              # Help Tab
              tabPanel("Help", 
                       includeHTML("helpFile.html")
              )
  )
)