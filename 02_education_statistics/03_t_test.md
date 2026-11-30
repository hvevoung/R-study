# t_tests on Simulated Reading Scores
Hyeyoung
2026-11-22

## Load data

The data are simulated reading fluency scores of 12 students. All values
are made up for practice.

``` r
#load tidyverse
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

## Paired t-test: pre-test vs post-test

``` r
#paired t-test: compare post-test and pre-test scores of the same students
t.test(scores$post_score, scores$pre_score, paired=TRUE)
```

        Paired t-test

    data:  scores$post_score and scores$pre_score
    t = 6.455, df = 9, p-value = 0.0001175
    alternative hypothesis: true mean difference is not equal to 0
    95 percent confidence interval:
     3.247741 6.752259
    sample estimates:
    mean difference 
                  5 

``` r
# independent t-test: compare gains between students with and without support
t.test(gain ~ gets_support, data = scores)
```

        Welch Two Sample t-test

    data:  gain by gets_support
    t = -11.569, df = 7.9816, p-value = 2.885e-06
    alternative hypothesis: true difference in means between group FALSE and group TRUE is not equal to 0
    95 percent confidence interval:
     -5.497251 -3.669416
    sample estimates:
    mean in group FALSE  mean in group TRUE 
               3.166667            7.750000 

## Interpretation

A paired t-test was conducted on the 10 students who had post-test
scores. On average, the post-test scores were 5 points higher than the
pre-test scores, and this difference was statistically significant,
t(9)=6.46, p\<.001. Therefore, the null hypothesis was rejected.
However, because the scores of students who did not receive additional
support also increased, the possibility of a practice effect or natural
improvement ove rtime cannot be ruled out.

A Welch two-sample t-test was conducted to compare gains between
students with and without additional support. The mean gain was 7.75
points for the support group (n=4) and 3.17 points for the non-support
group (n=6), and the gain of the support gorup was statistically
significantly larger, t(7.98) = 11.57, p \< 0.001. However, this result
alone cannot show that the additional support was effective, because the
support group started with much lower pre-test scores and had more room
to improve, students were not randomly assigned to the groups, and the
support group was small with two missing values.
