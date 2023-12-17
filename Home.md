ui <- fluidPage(
  theme = shinytheme("yeti"), # Apply a Bootstrap theme
  
  # Custom Styles for Grey and Dark Grey Backgrounds
  tags$head(
    tags$style(HTML("
      body {
        background-color: #f2f2f2; /* Light grey background */
        font-size: 120%
      }
      .tab-content {
        background-color: #d9d9d9; /* Slightly darker grey for tab content area */
        font-size: 120%
      }
      .panel {
        background-color: white; /* Medium grey for panels */
        color: #333; /* Dark text for better contrast */
        font-size: 120%
      }
      .panel-heading {
        background-color: #808080; /* Dark grey for panel headings */
        color: white; /* White text for better contrast */
        font-size: 120%
      }
      .navbar {
        background-color: #4d4d4d; /* Dark grey for navigation bar */
        font-size: 120%
      }
      .navbar-default .navbar-nav>.active>a {
        background-color: #5c5c5c; /* Slightly lighter grey for active tab */
        color: white;
        font-size: 120%
      }
      .btn-primary {
        background-color: #5c5c5c; /* Match buttons to active tab color */
        border-color: #4d4d4d;
        font-size: 120%
      }
      
      .custom-logo {
      margin-top: 20px;
      }
    "))
  ),
  
  title = "Prod_Perf",
  
  # Logo
  div(style = "text-align: center;",
      tags$img(src = "bayer.png", height = "100px", class = "custom-logo")
  ),
  
  # Style to hide shiny output errors
  tags$style(type = "text/css",
             ".shiny-output-error { visibility: hidden; }",
             ".shiny-output-error:before { visibility: hidden; }"
  ),
  
  # Tabset Panel
  tabsetPanel(id = 'inTabSet',
              tabPanel("Select_Data",
                       textOutput("user"),
                       DT::dataTableOutput("x"),
                       actionButton('submit_selectedData', 'Show selected data', class = "btn-primary")
              ),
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
              tabPanel("Usage_Log",
                       DT::dataTableOutput("usage_log")
              ),
              tabPanel("Help", 
                       includeHTML("helpFile.html")
              )
  )
)