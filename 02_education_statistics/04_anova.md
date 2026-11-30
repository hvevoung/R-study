# One-way ANOVA on Simulated Reading Scores
Hyeyoung
2026-12-01

## Load data

The data are simulated reading fluency scores of 12 students. All values
are made up for practice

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
# read the cleaned data from the data folder (one folder up)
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

## Pre-test scores by grade

``` r
# mean and spread of pre-test scores in each grade
scores |>
  group_by(grade) |>
  summarise(
    n=n(),
    mean_pre = mean(pre_score),
    sd_pre = sd(pre_score)
  )
```

    # A tibble: 3 × 4
      grade     n mean_pre sd_pre
      <dbl> <int>    <dbl>  <dbl>
    1     3     4     36.5   13.7
    2     4     4     39.5   14.3
    3     5     4     43     15.6

## One-way ANOVA

``` r
# turn grade into gorups (a foactor), not numbers
scores <- scores |> mutate(grade = factor(grade))

# one-way ANOVA: does the eman pre-test score differ by grade?
anova_resullt <-aov(pre_score ~ grade, data = scores)

# show the ANOVA table
summary(anova_resullt)
```

                Df Sum Sq Mean Sq F value Pr(>F)
    grade        2   84.7   42.33     0.2  0.822
    Residuals    9 1904.0  211.56               

## Interpretation

To examine whether the mean pre-test scores differed by grade, a one-way
ANOVA was conducted. The mean pre-test scores were 36.5 for grade 3,
39.5 for grade 4, and 43 for grade 5. However, the between-grade
variation was much smaller than the within-grade variation, and the
difference was not statistically significant, F(2, 9) = 0.20, p = .822.
Therefore, the null hypothesis could not be rejected, and there is no
evidence that the mean pre-test scores differ by grade. These results
should be interpreted with caution, because each grade had only four
students and students with and without support were mixed within each
grade.
