library(shiny)
library(shinythemes)
library(DT)

# Define UI
ui <- fluidPage(
  theme = shinytheme("cerulean"), # Apply the Cerulean Bootstrap theme

  # Custom Styles
  tags$head(
    tags$style(HTML("
      .tab-content {
        background-color: #f7f7f7;
      }
      .navbar {
        background-color: #0044cc;
      }
      .navbar-default .navbar-nav>.active>a {
        background-color: #007bff;
        color: white;
      }
      .panel {
        border-color: #007bff;
      }
      .panel-heading {
        background-color: #007bff;
        color: white;
      }
      .btn-primary {
        background-color: #007bff;
        border-color: #007bff;
      }
    "))
  ),

  title = "Prod_Perf",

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

# Run the app
shinyApp(ui = ui, server = function(input, output) {})
