# Boxplots (a.k.a. Box and Whisker Plots)


This is a step-by-step guide to building a boxplot using `ggplot2`.
While you would typically write all components in a single code block
using `+` to connect elements, we hope splitting the code will
illustrate how each snippet contributes to the final visualization.

## Load libraries

``` r
library(ggplot2)
library(data.table)
library(apde.graphs)
```

## Import & preview synthetic data

``` r
dt <- apde.graphs::lifespanDT_raw
head(dt)
```

| city   | sex    | lifespan | region        |
|:-------|:-------|---------:|:--------------|
| Athens | Female |       52 | Mediterranean |
| Athens | Female |       50 | Mediterranean |
| Athens | Female |       54 | Mediterranean |
| Athens | Female |       54 | Mediterranean |
| Athens | Female |       66 | Mediterranean |
| Athens | Female |       59 | Mediterranean |

## Create initial boxplot

Start with a basic boxplot showing lifespan distributions by city.

``` r
myplot <- ggplot(dt, 
                 aes(x = city, 
                     y = lifespan)) +
  geom_boxplot(staplewidth = 0.8)     # width of end caps on whiskers (0 = none, 1 = full box width)
```

![](boxplots_by_group_files/figure-commonmark/display_initial-1.png)

## Add color scheme

Add custom colors to the boxplots and points.

``` r
myplot <- myplot +
  # Update boxplot colors
  geom_boxplot(fill = '#1B9E77',     # fill for boxes
               color = '#333333',    # box outlines
               alpha = 0.6,          # transparency
               staplewidth = 0.8)    # width of end caps on whiskers (0 = none, 1 = full box width)
```

![](boxplots_by_group_files/figure-commonmark/display_with_colors-1.png)

## Format axes

Add custom axis labels and adjust the scale.

``` r
myplot <- myplot +
  labs(title = "Distribution of Lifespans in Ancient Cities",
       x = "",                                       # no x-axis label needed
       y = "Age (years)") +   
  scale_y_continuous(breaks = seq(0, 100, by = 10))  # set y-axis breaks every 10 years
```

![](boxplots_by_group_files/figure-commonmark/display_with_axes-1.png)

## Add APDE customizations

The `apde_caption()` and `apde_theme()` elements are from the
`apde.graphs` package, not `ggplot2`.

``` r
myplot <- myplot +
  apde_theme() +
  apde_caption(data_source = "Synthetic dataset")
```

![](boxplots_by_group_files/figure-commonmark/display_with_theme-1.png)

## Rotate horizontally

Convert to horizontal orientation for better readability.

``` r
myplot <- myplot +
  coord_flip()
```

![](boxplots_by_group_files/figure-commonmark/display_flipped-1.png)

## Tweak theme

Left justify city names.

``` r
myplot <- myplot +
  theme(
    axis.text.y = element_text(hjust = 0) # hjust = 0 = left, hjust = 1 = right, hjust = 0.5 = center
    )
```

![](boxplots_by_group_files/figure-commonmark/display_theme_tweak-1.png)

## Add individual points (OPTIONAL)

Add jittered points to show the distribution of individual data points.
While these points are not part of a standard boxplot, their display may
help the many people who do not know how to properly read a boxplot.

``` r
myplot <- myplot +
  geom_jitter(width = 0.2,           # amount of horizontal jitter
              alpha = 0.2,           # transparency
              size = 0.5,            # point size
              color = '#7570B3')     # color for points
```

![](boxplots_by_group_files/figure-commonmark/display_with_points-1.png)

## Add a point for the mean (OPTIONAL)

Box plots do not normally display the mean. However, you may want to
display the mean to assess whether it is substantially different from
the median.

``` r
myplot <- myplot +
  stat_summary(fun = "mean",
              geom = "point",
              shape = 23,          # point shape (diamond)
              size = 3,            # point size
              fill = "white",      # fill color
              color = "black")     # border color
```

![](boxplots_by_group_files/figure-commonmark/display_with_stats-1.png)

## Save the plot

``` r
ggsave('boxplot_ancient_city_lifespans.jpg',
       myplot,
       width = 11,
       height = 8.5,
       dpi = 600,
       units = 'in')
```

– *Created by dcolombara, 2025-01-09*
