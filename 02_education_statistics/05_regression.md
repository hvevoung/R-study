# Correlation and Regression on Simulated Reading Scores
Hyeyoung
2026-12-02

## Load data

The data are simulated reading fluency scores of 12 students. All values
are made up for practice.

``` r
# load tidyverse
library(tidyverse)
```

    Warning: package 'ggplot2' was built under R version 4.4.3

    Warning: package 'tidyr' was built under R version 4.4.3

    Warning: package 'readr' was built under R version 4.4.3

    Warning: package 'stringr' was built under R version 4.4.1

    Warning: package 'forcats' was built under R version 4.4.1

    Warning: package 'lubridate' was built under R version 4.4.3

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.1.4     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.2     ✔ tibble    3.2.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.0.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
#read the cleaned data from the data folder (one folder up)
scores <- read_csv("../data/reading_scores_clean.csv")
```

    Rows: 12 Columns: 6
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): student_id
    dbl (4): grade, pre_score, post_score, gain
    lgl (1): gets_support

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

## Correlation between pre-test and post-test scores

``` r
# correlation test between pre-test and post-test scores
cor.test(scores$pre_score, scores$post_score)
```

        Pearson's product-moment correlation

    data:  scores$pre_score and scores$post_score
    t = 34.689, df = 8, p-value = 5.215e-10
    alternative hypothesis: true correlation is not equal to 0
    95 percent confidence interval:
     0.9855282 0.9992473
    sample estimates:
          cor 
    0.9966924 

## Scatter plot

``` r
ggplot(scores, aes(x = pre_score, y = post_score)) + geom_point() + geom_smooth(method = 'lm', se = TRUE) + labs(title = "Pre-test and post-test reading scores", x= "Pre-test score", y ="Post-test score")
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 2 rows containing non-finite outside the scale range
    (`stat_smooth()`).

    Warning: Removed 2 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](05_regression_files/figure-commonmark/unnamed-chunk-3-1.png)

## Simple Linear Regression

``` r
# simple linear regression: predict post-test scores from pre-test scores 
model <-  lm(post_score ~ pre_score, data = scores)

# show the regression results
summary(model)
```

    Call:
    lm(formula = post_score ~ pre_score, data = scores)

    Residuals:
        Min      1Q  Median      3Q     Max 
    -1.4962 -0.5385 -0.1711  0.6746  1.3563 

    Coefficients:
                Estimate Std. Error t value Pr(>|t|)    
    (Intercept) 12.41394    1.05082   11.81 2.42e-06 ***
    pre_score    0.82514    0.02379   34.69 5.22e-10 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 0.933 on 8 degrees of freedom
      (2 observations deleted due to missingness)
    Multiple R-squared:  0.9934,    Adjusted R-squared:  0.9926 
    F-statistic:  1203 on 1 and 8 DF,  p-value: 5.215e-10
