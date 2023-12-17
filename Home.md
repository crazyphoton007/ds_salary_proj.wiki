library(shiny)
library(shinythemes)
library(DT)

ui <- fluidPage(
  theme = shinytheme("flatly"),  # Apply a Bootstrap theme

  titlePanel("My Shiny App"),  # Title of the app

  sidebarLayout(
    sidebarPanel(
      # Insert the logo image above the search bar
      tags$img(src = "bayer.png", height = "100px", style = "display: block; margin-left: auto; margin-right: auto; margin-bottom: 20px;"),

      # Search bar (selectize input) and other inputs
      selectizeInput("st_columns", "Columns to sort by",
                     choices = c("desc(FIELD_NAME)", "desc(PRODUCT)", "desc(RM)",
                                 "desc(YLD)", "desc(LYLD)",
                                 "desc(MST)", "desc(TWT)",
                                 "FIELD_NAME", "PRODUCT", "RM",
                                 "LYLD",
                                 "MST", "TWT", "YLD"), 
                     multiple = TRUE),
      
      # Additional sidebar content can be added here
    ),
    
    mainPanel(
      # Main panel content goes here
      tabsetPanel(id = 'inTabSet',
        tabPanel("Select_Data",
                 textOutput("user"),
                 DT::dataTableOutput("x"),
                 actionButton('submit_selectedData', 'Show selected data')
        ),
        tabPanel("Output_Data",
                 DT::dataTableOutput('y')
                 # Add more content if needed
        ),
        tabPanel("Usage_Log",
                 DT::dataTableOutput("usage_log")
                 # Add more content if needed
        ),
        tabPanel("Help", 
                 includeHTML("helpFile.html")
        )
      )
    )
  )
)

server <- function(input, output) {
  # Server logic for the app
}

shinyApp(ui = ui, server = server)
