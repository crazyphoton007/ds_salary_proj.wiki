get_country_data <- function(country, condition_str = NULL) {
  if (params$country == "usa") {
    df <- dfS.usa
  } else if (params$country == "can") {
    df <- dfS.can
  } else {
    stop("Invalid country specified.")
  }
  if (!is.null(condition_str)) {
    df <- df[eval(parse(text=condition_str)), ]
  }
  return(df)
}
