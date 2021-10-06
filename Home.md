# R4DS 101
Some of my favorite functions to start in R for Data Science! 🧑‍💻

### 1. `skim()` from {[skimr](https://github.com/ropensci/skimr)}
Display summary statistics the user can skim quickly to understand their data;

### 2. `count()` from {[tidyverse/dplyr](https://dplyr.tidyverse.org/reference/count.html)}
Quickly count the unique values of one or more variables;

### 3. `fct_lump()` from {[tidyverse/forcats](https://forcats.tidyverse.org/reference/fct_lump.html)}
Lump together factor levels into "other";

### 4. `fct_reorder` from {[tidyverse/forcats](https://forcats.tidyverse.org/reference/fct_reorder.html)}
Reorder factor levels by sorting along another variable;

### 5. `slice` from {[tidyverse/dplyr](https://dplyr.tidyverse.org/reference/slice.html)}
Subset rows using their positions;

### 6. `gt()` from {[gt](https://gt.rstudio.com/)} and `gt_color_box()`/`gt_sparkline()` from {[gtExtras](https://jthomasmock.github.io/gtExtras/)}
For the best static tables;

### 7. `clean_names()` from {[tidyverse/janitor](https://cran.r-project.org/web/packages/janitor/vignettes/janitor.html)}
Convert table names to a uniform case (default: snake_case) and handles problematic variable names;

### 8. `glue()` from {[tidyverse/glue](https://github.com/tidyverse/glue)}
Glue offers interpreted string literals that are small, fast, and dependency-free;

### 9. `geom_quasirandom()` from {[ggbeeswarm](https://github.com/eclarke/ggbeeswarm)}
Plots "column scatter plots" without overplotting;

### 10. `gghighlight()` from {[gghighlight](https://cran.r-project.org/web/packages/gghighlight/vignettes/gghighlight.html)}
Highlight data based on defined criteria;

### 11. `comma()`, `percent()` and others from {[scales](https://scales.r-lib.org/)}
Convert ugly numbers to pretty numbers;

### 12. `element_markdown()` from {[ggtext](https://github.com/wilkelab/ggtext)}
The ggtext package provides simple Markdown and HTML rendering for ggplot2.

### 13. {[patchwork](https://patchwork.data-imaginist.com/)}
Patchwork provides rich support for arbitrarily complex layouts with full alignment. 

***

## Other core/essential functions:
- `read_csv()`, `read_tsv()`, `read_delim()`;
- `mutate()`;
- `filter()`;
- `select()`;
- `group_by()` and `summarise()`;
- `pivot_wider()` and `pivot_longer()`;
- `left_join()`, `inner_join()`, `full_join()`;

## For `ggplot()` functions:
- `labs(x = ..., y = ..., title = ..., color = ...)`
- `coord_flip()`
- `scale_*_continuous(expand = c(0,0,0.1,0)`
