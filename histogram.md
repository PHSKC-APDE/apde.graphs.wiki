# Histograms


This is a step-by-step guide to building histograms using both base R’s
`hist()` function and `ggplot2`. While `ggplot2` is preferred for
publication-quality graphics, base R’s `hist()` function is often
sufficient for quick data exploration. For the `ggplot2` portion, you
would typically write all components in a single code block using `+` to
connect elements, but we hope splitting the code will illustrate how
each snippet contributes to the final visualization.

## Load libraries

``` r
library(ggplot2)
library(data.table)
library(apde.graphs)
```

## Import & preview data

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

## Quick data exploration with base R

Base R’s `hist()` function provides a quick way to examine
distributions.

### Basic histogram

``` r
hist(dt$lifespan)
```

![](histogram_files/figure-commonmark/basic_hist-1.png)

### Customized base R histogram

Add some basic customization to improve readability.

``` r
hist(dt$lifespan,
     main = "Distribution of Lifespans in Ancient Cities",
     xlab = "Age (years)",
     ylab = "Frequency",
     breaks = 30,          # number of bins
     col = "#1B9E77",      # bar color
     border = "white")     # border color
```

![](histogram_files/figure-commonmark/custom_hist-1.png)

## Create initial ggplot2 histogram

Now let’s create a more polished histogram using `ggplot2`.

``` r
myplot <- ggplot(dt, aes(x = lifespan)) +
  geom_histogram()  
```

![](histogram_files/figure-commonmark/display_initial-1.png)

## Define bins and colors

Add the number of desired bins and custom colors to the bars and
borders.

``` r
myplot <- ggplot(dt, aes(x = lifespan)) +
  geom_histogram(bins = 30,       # number of bins
                fill = "#1B9E77", # bar color
                color = "white",  # border color
                alpha = 0.8)      # transparency
```

![](histogram_files/figure-commonmark/display_with_colors-1.png)

<div class="note-box"
style="background-color: #f8f9fa; padding: 1em; border-left: 4px solid #1b9e77; margin: 1em 0;">

<b>Why do the histograms look different?</b><br/>You may have noticed
that `hist()` and `ggplot2::geom_histogram()` produced histograms with
slightly different shapes – despite instructing both to use 30 bins. The
difference occurs because these functions use different methods for
calculating bin widths. Base R’s `hist()` function uses a method called
Sturges’ formula to suggest bin widths and adjusts the bin edges to
“pretty” values (like whole numbers). This can result in slightly uneven
bin widths. In contrast, `ggplot2::geom_histogram()` divides the data
range into exactly the specified number of equal-width bins, leading to
consistent bin widths.

</div>

## Format axes

Add custom axis labels and adjust the scale.

``` r
myplot <- myplot +
  labs(title = "Distribution of Lifespans in Ancient Cities",
       x = "Age (years)",
       y = "Count") +
  scale_x_continuous(breaks = seq(0, 100, by = 10))  # x-axis breaks every 10 years
```

![](histogram_files/figure-commonmark/display_with_axes-1.png)

## Add APDE customizations

The `apde_caption()` and `apde_theme()` elements are from the
`apde.graphs` package, not `ggplot2`.

``` r
myplot <- myplot +
  apde_theme() +
  apde_caption(data_source = "Synthetic dataset")
```

![](histogram_files/figure-commonmark/display_with_theme-1.png)

## Add mean reference line

Add a vertical line for the mean lifespan.

``` r
mean_lifespan <- mean(dt$lifespan)

myplot <- myplot +
  geom_vline(xintercept = mean_lifespan, # use geom_hline for horizontal lines
             linetype = "dashed",        # options: twodash, solid, longdash, dotted, dotdash, dashed, blank
             color = "#333333",          # color of line
             linewidth = 1)              # thickness of line
```

![](histogram_files/figure-commonmark/display_with_mean-1.png)

## Add mean annotation

``` r
myplot <- myplot +
  annotate("text",
           x = mean_lifespan + 1,                          # offset text to the right of the line
           y = max(ggplot_build(myplot)$data[[1]]$count),  # place near top
           hjust = 0,                                      # left-align text
           label = paste("Mean:", round(mean_lifespan, 1), "years"))
```

![](histogram_files/figure-commonmark/display_with_annotation-1.png)

## Save the plot

`ggsave()` automatically detects file type from filename extension
(.jpg, .png, .pdf, etc.).

``` r
ggsave('ancient_cities_lifespan_hist.jpg',
       myplot,
       width = 11,
       height = 8.5,
       dpi = 600,
       units = 'in')
```

– *Created by Danny Colombara, January 8, 2025*
