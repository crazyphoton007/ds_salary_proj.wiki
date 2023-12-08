# Plotting the data
p <- ggplot(data = data, aes(x = STAGE, y = yield_advantage)) +
    geom_bar(aes(fill = ifelse(yield_advantage == 0, NA, before_after_stage)), stat = "identity", colour = NA, position = "dodge") +
    # ... [rest of the code]
