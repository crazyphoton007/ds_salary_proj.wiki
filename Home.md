server <- function(input, output, session) {
    
    # Monsanto server
    userMonsanto<-reactive({
        user1<-ifelse(is.null(session$user),'nobody',tolower(session$user))
        print(paste('HERE1',user1))
        user1
    })
    
    # Amazon AWS environment
    userAmazon<-reactive({
        query <- parseQueryString(session$clientData$url_search)
        user2 <- ifelse(is.null(query$user),'nobody',tolower(query$user))
        print(paste('HERE2',user2))
        user2
        
    })
    
    curUser <- reactive ({
        if(userMonsanto() == 'nobody') {
            if(userAmazon() == 'nobody') {
                uid = 'nobody'
            } else {
                uid = userAmazon()
            }
        } else {
            uid = userMonsanto()
        }
        print(paste('HERE:',uid))
        uid
    })
    
    # show the rows of the column REGION, could be expanded to include other columns for finer control if needed
    allowedToView_df <- reactive({
        thisUser <- curUser()
        # thisUser <- 'nobody'
        # thisUser <- 'xxli4_v'
        viewUser<- global_allowed_user_df %>%
            dplyr::filter( (EMAIL==thisUser) | (USER_ID==thisUser) | (USER_ID_V==thisUser) ) %>% 
            # dplyr::filter( (USER_ID=='nobody') | (USER_ID_V=='nobody_v') ) %>% 
            dplyr::select(-c(USER_ID,USER_ID_V,EMAIL)) 
        
        # viewUser <- as.data.frame(unclass(viewUser)) 
        
        # viewUser[sapply(viewUser, is.character)] <- lapply(viewUser[sapply(viewUser, is.character)], as.factor)
        return(viewUser)
    })