# Bump Plots


This is a step-by-step guide to building a bump plot using `ggplot2`.
While you would typically write all components in a single code block
using `+` to connect elements, we hope splitting the code will
illustrate how each snippet contributes to the final visualization.

## Load libraries

``` r
library(ggplot2)
library(data.table)
library(apde.graphs)
library(ggrepel)
```

## Import and preview data

The majorsDT dataset is included in the apde.graphs package for
demonstration purposes.

``` r
dt <- apde.graphs::majorsDT
head(dt)
```

| year | school          | major       | ranking | count |  rate | rate_lower | rate_upper |
|-----:|:----------------|:------------|--------:|------:|------:|-----------:|-----------:|
| 2016 | Engineering     | Engineering |       1 |   749 | 0.075 |      0.070 |      0.080 |
| 2016 | Engineering     | Comp Sci    |       2 |   697 | 0.070 |      0.065 |      0.075 |
| 2016 | Liberal Arts    | Psychology  |       3 |   625 | 0.063 |      0.058 |      0.067 |
| 2016 | Business        | Management  |       4 |   497 | 0.050 |      0.046 |      0.054 |
| 2016 | Health Sciences | Nursing     |       5 |   466 | 0.047 |      0.043 |      0.051 |
| 2016 | Business        | Finance     |       6 |   299 | 0.030 |      0.027 |      0.033 |

## Create initial line plot

Start with basic lines and points showing the ranking changes for each
major.

``` r
myplot <- ggplot(dt, 
                 aes(x = year, 
                     y = ranking, 
                     group = major)) +
  geom_line(aes(color = major), linewidth = 1) + # lines connecting points
  geom_point(aes(color = major), size = 3)       # points for each year
```

![](bump_plot_files/figure-commonmark/display_initial-1.png)

## Format axes

Format x-axis to show all years. Reverse y-axis so rank 1 appears at the
top.

``` r
myplot <- myplot +
  scale_x_continuous(breaks = 2016:2025,                       # show every year
                    expand = expansion(mult = c(0, 0.1))) +    # pad right side of graph for eventual labels
  scale_y_reverse(breaks = 1:10)                               # reverse y-axis for ranks
```

![](bump_plot_files/figure-commonmark/display_with_axes-1.png)

## Add titles

Add title and subtitle, remove y-axis label since ranking is
self-explanatory.

``` r
myplot <- myplot +
  labs(title = "Top 10 Majors at Neverland University",
       subtitle = "2016-2025",
       x = "Year",
       y = "")
```

![](bump_plot_files/figure-commonmark/display_with_titles-1.png)

## Add APDE customizations

The `apde_caption()` and `apde_theme()` elements are from the
`apde.graphs` package, not `ggplot2`.

``` r
myplot <- myplot +
  apde_theme() +
  apde_caption(data_source = "apde.graphs::majorsDT")
```

![](bump_plot_files/figure-commonmark/display_with_theme-1.png)

## Prepare for labeling

With many categories, a color-coded legend can be challenging to read.
Instead, we’ll label each line directly at their start and end points.

First, create a sub-dataset with the first and last year that each major
was in the top 10. We’ll use this to identify where to place our text.

``` r
end_labels <- majorsDT[, .(
  year_start = min(year),
  ranking_start = ranking[which.min(year)],
  year_end = max(year),
  ranking_end = ranking[which.max(year)]
), by = major]

end_labels <- rbind(
  end_labels[, .(year = year_start, ranking = ranking_start, major)],
  end_labels[, .(year = year_end, ranking = ranking_end, major)]
)
```

## Hide legend and grid lines

Hide the legend since we will use labels. Also remove grid lines and
adjust margins.

``` r
myplot <- myplot +
  theme(legend.position = "none",                    # remove legend
        panel.grid.major = element_blank(),          # remove grid lines
        plot.margin = margin(r = 10, l = 10,         # adjust plot margins
                           t = 10, b = 10))
```

![](bump_plot_files/figure-commonmark/display_drop_legends-1.png)

## Add initial labels

Add the labels that we identified in `end_labels`.

``` r
myplot_initial <- myplot +
  geom_text(data = end_labels,
                  aes(label = major, color = major),
                  hjust = -0.1, size = 3)            
```

![](bump_plot_files/figure-commonmark/display_with_initial_labels-1.png)

## Optimize label placement

As you can see, the labels in `myplot_initial` aren’t optimally placed
for readability. Let’s try again. This time we’ll use
`ggrepel::geom_text_repel` for the interior points (2017-2024) to avoid
overlapping. For the exterior points (2016 and 2025) we will use custom
formatting to ensure they are outside the main body of the graph.

``` r
myplot <- myplot +
# Add labels for 2016 (start year)
  geom_text(data = dt[ranking %in% 1:10 & year == "2016"],
            aes(label = major, color = major),
            hjust = 0, nudge_x = -.9, size = 3) +
# Add labels for 2025 (end year)
  geom_text(data = dt[ranking %in% 1:10 & year == "2025"],
            aes(label = major, color = major),
            hjust = 0, nudge_x = .2, size = 3) +
# Add labels for 2017:2024
  geom_text_repel(data = end_labels[year %in% 2017:2024],
                aes(label = major, color = major),
                hjust = -0.1, size = 3) 
```

![](bump_plot_files/figure-commonmark/display_final-1.png)

## Save the plot

ggsave() automatically detects file type from filename extension (.jpg,
.png, .pdf, etc.).

``` r
ggsave('top_majors_bump.jpg',
       myplot,
       width = 11,
       height = 8.5,
       dpi = 600,
       units = 'in')
```

– *Created by dcolombara, 2025-02-04*
