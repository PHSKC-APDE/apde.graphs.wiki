# Forest Plots (Point Estimates with Error Bars)


This is a step-by-step guide to building a forest plot (i.e., point
estimates with error bars) using `ggplot2`. While you would typically
write all components in a single code block using `+` to connect
elements, we hope splitting the code will illustrate how each snippet
contributes to the final visualization.

## Load libraries

``` r
library(ggplot2)
library(data.table)
library(apde.graphs)
```

## Import & preview data

``` r
# Get breastfeeding initiation data
dt <- apde.graphs::breastfedDT

# Get breastfeeding initiation for King County as a whole
kc_avg <- dt[tab == 'demgroups' & cat1_group == 'King County', result]

# Get breastfeeding initiation by education level
dt <- dt[tab == 'demgroups' & cat1 == 'Education'] 

# Modify significance column because NA values will make ggplot2 grumpy
dt[, significance := fifelse(is.na(significance), 
                             'Not significantly different', 
                             'Significantly different')]

head(dt)
```

| tab | indicator_key | year | cat1 | cat1_group | cat1_varname | result | lower_bound | upper_bound | significance | caution | suppression |
|:---|:---|:---|:---|:---|:---|---:|---:|---:|:---|:---|:---|
| demgroups | breastfed | 2018-2022 | Education | 9th-12th grade, no diploma | edu_grp | 0.918 | 0.911 | 0.925 | Significantly different | NA | NA |
| demgroups | breastfed | 2018-2022 | Education | \<= 8th grade | edu_grp | 0.922 | 0.911 | 0.934 | Significantly different | NA | NA |
| demgroups | breastfed | 2018-2022 | Education | Associate degree | edu_grp | 0.962 | 0.958 | 0.967 | Not significantly different | NA | NA |
| demgroups | breastfed | 2018-2022 | Education | Bachelor’s degree | edu_grp | 0.976 | 0.975 | 0.978 | Significantly different | NA | NA |
| demgroups | breastfed | 2018-2022 | Education | Doctorate or Professional degree | edu_grp | 0.970 | 0.966 | 0.974 | Significantly different | NA | NA |
| demgroups | breastfed | 2018-2022 | Education | High school graduate or GED | edu_grp | 0.943 | 0.939 | 0.947 | Significantly different | NA | NA |

## Create initial point plot

Start with basic points showing the estimate for each education level.

``` r
myplot <- ggplot(dt, 
                 aes(x = result,
                     y = cat1_group)) +
  geom_point(size = 3)
```

![](forest_plot_files/figure-commonmark/display_initial-1.png)

## Add color to the aesthetic

Add color the aesthetic at the start so we won’t have to back track
later.

``` r
myplot <- ggplot(dt, 
                 aes(x = result,
                     y = cat1_group, 
                     color = significance)) +  # color will differ by significance
  geom_point(size = 3)
```

![](forest_plot_files/figure-commonmark/display_initial_colored-1.png)

## Add error bars

Add error bars showing the 95% confidence intervals.

``` r
myplot <- myplot +
  geom_errorbarh(aes(xmin = lower_bound,  # horizontal error bar
                    xmax = upper_bound),
                height = 0.2)             # height of error bar end caps
```

![](forest_plot_files/figure-commonmark/display_with_errorbars-1.png)

## Format axes

Format x-axis as percentage and set limits.

``` r
myplot <- myplot +
  scale_x_continuous(labels = scales::percent,   # display decimals as percentages
                    limits = c(0.9, 1),          # limit to 90-100% 
                    breaks = seq(0.9, 1, 0.025)) # 2.5 percentage point breaks
```

![](forest_plot_files/figure-commonmark/display_with_axes-1.png)

## Specify colors

Specify custom colors based on statistical significance.

``` r
myplot <- myplot +
  scale_color_manual(
        values = c("Significantly different" = "#1B9E77", 
                   "Not significantly different" = "#7570B3"),
                    name = "Compared to King County average")  # legend title
```

![](forest_plot_files/figure-commonmark/display_with_colors-1.png)

## Add titles

``` r
myplot <- myplot +
  labs(title = "Breastfeeding Initiation by Education Level",
       subtitle = "King County, 2018-2022",
       x = "",           # no x-axis title needed
       y = "")           # no y-axis title needed
```

![](forest_plot_files/figure-commonmark/display_with_titles-1.png)

## Add APDE customizations

The `apde_caption()` and `apde_theme()` elements are from the
`apde.graphs` package, not `ggplot2`.

``` r
myplot <- myplot +
  apde_theme() +
  apde_caption(data_source = "Synthetic dataset")
```

![](forest_plot_files/figure-commonmark/display_with_theme-1.png)

## Tweak default theme

Remove grid lines.

``` r
myplot <- myplot +
  theme(panel.grid.major.y = element_blank()) # eliminate horizontal grid lines
```

![](forest_plot_files/figure-commonmark/display_adjusted_theme-1.png)

## Annotations for King County average

Add a vertical line and text to note the King County average.

``` r
myplot <- myplot +
  geom_vline(xintercept = kc_avg,   # vline for vertical & hline for horizontal
             linetype = "dashed",   # options: twodash, solid, longdash, dotted, dotdash, dashed, blank
             color = "grey") +      # line color
  annotate(geom = 'text',
    label = "King County average",
    x = 0.958,                     # centered at 95.8%
    y = 8,                         # center on the 8th categorical from the bottom
    color = 'grey',                # font color
    angle = 90,                    # font rotation
    hjust = 1)                     # horizontal justification
```

![](forest_plot_files/figure-commonmark/display_with_reference-1.png)

## An alternative more modern style

Create a more modern graphic using squares instead of dots and thicker
error bars.

``` r
modern_plot <- ggplot(dt, 
                     aes(x = result,
                         y = cat1_group, 
                         color = significance)) +                # color will differ by significance
  
  # Add thick error bars with transparency
  geom_errorbarh(aes(xmin = lower_bound,                         # horizontal error bar
                     xmax = upper_bound),
                 height = 0,                                     # no vertical ends
                 linewidth = 3,                                  # very thick lines
                 alpha = 0.6) +                                  # transparency
  
  # Add squares on top of error bars
  geom_point(size = 3,                                           # larger points
             shape = 15,                                         # square shape
             alpha = 1) +                                        # fully opaque
  
  # Add other plot elements
  scale_x_continuous(labels = scales::percent,                   # display decimals as percentages
                    limits = c(0.9, 1),                          # limit to 90-100% 
                    breaks = seq(0.9, 1, 0.025)) +               # 2.5 percentage point breaks
  
  scale_color_manual(
            values = c("Significantly different" = "#1B9E77", 
                   "Not significantly different" = "#7570B3"),
                    name = "Compared to King County average") +  # legend title
  
  geom_vline(xintercept = kc_avg,                                # vertical line
             linetype = "dashed",                                # options: twodash, solid, longdash, dotted, etc.
             color = "grey",                                     # line color
             linewidth = 0.8) +                                  # slightly thicker reference line
  
  annotate(geom = 'text',
           label = "King County average",
           x = 0.958,                                            # centered at 95.8%
           y = 8,                                                # center on the 8th categorical from the bottom
           color = 'grey',                                       # font color
           angle = 90,                                           # font rotation
           hjust = 1) +                                          # horizontal justification
  
  labs(title = "Breastfeeding Initiation by Education Level",
       subtitle = "King County, 2018-2022",
       x = "",                                                   # no x-axis labels
       y = "") +                                                 # no y-axis labels
  
  apde_theme() +
  apde_caption(data_source = "Synthetic dataset") +
  
  theme(panel.grid.major.y = element_blank() )                   # eliminate horizontal grid lines
```

![](forest_plot_files/figure-commonmark/display_modern-1.png)

## Save the plot

``` r
# Save traditional version
ggsave('breastfeeding_by_education.jpg',
       myplot,
       width = 11,
       height = 8.5,
       dpi = 600,
       units = 'in')

# Save modern version
ggsave('breastfeeding_by_education_modern.jpg',
       modern_plot,
       width = 11,
       height = 8.5,
       dpi = 600,
       units = 'in')
```

– *Created by dcolombara, 2025-01-09*
