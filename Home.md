library(shiny)
library(shinythemes)
library(DT)

ui <- fluidPage(
  theme = shinytheme("spacelab"), # Apply a Bootstrap theme
  
  # Custom Styles for Grey and Dark Grey Backgrounds
  tags$head(
    tags$style(HTML("
      body {
        background-color: #f2f2f2; /* Light grey background */
        font-size: 110%; /* Increase font size */
      }
      .tab-content {
        background-color: #d9d9d9; /* Slightly darker grey for tab content area */
      }
      .panel {
        background-color: #a6a6a6; /* Medium grey for panels */
        color: #333; /* Dark text for better contrast */
      }
      .panel-heading {
        background-color: #808080; /* Dark grey for panel headings */
        color: white; /* White text for better contrast */
      }
      .navbar {
        background-color: #4d4d4d; /* Dark grey for navigation bar */
      }
      .navbar-default .navbar-nav>.active>a {
        background-color: #5c5c5c; /* Slightly lighter grey for active tab */
        color: white;
      }
      .btn-primary {
        background-color: #5c5c5c; /* Match buttons to active tab color */
        border-color: #4d4d4d;
      }
      .custom-logo {
        margin-top: 20px; /* Adds space above the logo */
      }
      .search-icon {
        margin-right: 5px;
      }
    "))
  ),
  
  title = "Prod_Perf",

  # Logo with added top margin
  div(style = "text-align: center;",
      tags$img(src = "bayer.png", height = "100px", class = "custom-logo")
  ),
  
  # Style to hide shiny output errors
  tags$style(type = "text/css",
             ".shiny-output-error { visibility: hidden; }",
             ".shiny-output-error:before { visibility: hidden; }"
  ),
  
  # Tabset Panel with Search Icon
  tabsetPanel(id = 'inTabSet',
    tabPanel("Select_Data",
      div(style = "display: flex; align-items: center;",
          span(class = "fa fa-search search-icon"),
          textOutput("user")
      ),
      DT::dataTableOutput("x"),
      actionButton('submit_selectedData', 'Show selected data', class = "btn-primary")
    ),
    tabPanel("Output_Data",
      div(style = "display: flex; align-items: center;",
          span(class = "fa fa-search search-icon"),
          selectizeInput("st_columns", "Columns to sort by",
                         choices = c("desc(FIELD_NAME)", "desc(PRODUCT)", "desc(RM)",
                                     "desc(YLD)", "desc(LYLD)",
                                     "desc(MST)", "desc(TWT)",
                                     "FIELD_NAME", "PRODUCT", "RM",
                                     "LYLD",
                                     "MST", "TWT", "YLD"), multiple = TRUE)
      ),
      DT::dataTableOutput('y'),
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

server <- function(input, output) {
  # Server logic here
}

shinyApp(ui = ui, server = server)
