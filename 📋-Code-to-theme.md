Code to my default theme:

```{r}
library(hrbrthemes)
library(ggtext)
theme_set(
  theme_ipsum_rc(grid = 'XY') +
    theme(
      plot.title.position = "plot",
      plot.margin = margin(25,25,25,25),
      axis.title.x = element_markdown(hjust = .5, size = 12, margin = margin(10,0,0,0)),
      axis.title.y = element_markdown(hjust = .5, size = 12, margin = margin(0,10,0,0)),
      plot.subtitle = element_markdown(family = 'Roboto Condensed', color = 'grey60')
    )
)
```