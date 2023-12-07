library(ggplot2)
library(dplyr)
library(data.table)

rm_yield_barplot <- function(data, rm_group, label_shift, ylim, facet_ncol, adv_stage = 'ND2024') {
  # Create all combinations of factors
  complete_data <- expand.grid(
    STAGE = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage),
    MARKET = rm_group,
    before_after_stage = unique(data$before_after_stage),
    stringsAsFactors = FALSE
  )

  # Join with original data
  data <- left_join(complete_data, data, by = c("STAGE", "MARKET", "before_after_stage"))

  # Handle missing values
  data$yield_advantage[is.na(data$yield_advantage)] <- 0

  # Convert to data.table and set factor levels
  data <- data.table(data)
  data[, `:=`(
    MARKET = factor(MARKET, levels = rm_group),
    STAGE = factor(STAGE, levels = c("PS1", "PS2", "PS2.5", "PS3", "PS4", adv_stage)),
    before_after_stage = factor(before_after_stage)
  )]

  # Check if the data frame is empty after filtering
  if (nrow(data) == 0) {
    print(paste("No data available for", paste(rm_group, collapse = ", ")))
    return()
  }
  
  # Plotting the data
  ggplot(data, aes(x = STAGE, y = yield_advantage, fill = before_after_stage)) +
    geom_bar(stat = "identity", position = position_dodge(width = 0.70), width = 0.7) +
    geom_text(aes(label = ifelse(yield_advantage == 0, "", round(yield_advantage, 1))),
              position = position_dodge(width = 0.75), size = 3, vjust = label_shift) +
    coord_cartesian(ylim = ylim) +
    facet_wrap(~ MARKET, ncol = facet_ncol, scales = "free") +
    scale_fill_manual(name = "",
                      values = c("ADVANCED_STAGE" = "#149A40", "PRODUCT_STAGE" = "#81CFEB")) +
    labs(y = "",
         x = "") +
    theme_minimal() +
    theme(
      legend.position = "bottom",
      strip.background = element_rect(fill = "white", colour = "black", size = 1),
      strip.text = element_text(size = 16, face = "bold"),
      panel.background = element_rect(fill = "white"),
      panel.spacing = unit(1, "lines"),
      panel.grid.major = element_blank(),
      panel.grid.minor = element_blank(),
      panel.border = element_rect(colour = "black", fill = NA, size = 1),
      axis.text.x = element_text(angle = 45, hjust = 1)
    )
}
