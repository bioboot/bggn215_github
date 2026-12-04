# Class 19: Pertussis Mini-Project
Barry

- [Background](#background)
- [Case numbers from the CDC](#case-numbers-from-the-cdc)
- [CMI-PB](#cmi-pb)
- [Side-note: working with dates](#side-note-working-with-dates)
- [Joining multiple tables](#joining-multiple-tables)
- [Focus on IgG only](#focus-on-igg-only)

## Background

Pertussis (a.k.a. whooping cough) is a lung infection caused by the
bacteria *B. Petussis*.

Anyone of any age can become infected but it is most dangerous for
infants under 1 year old.

## Case numbers from the CDC

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time.

``` r
library(readr)
cdc <- read_csv("pertussis.csv")

head(cdc)
```

    # A tibble: 6 × 3
       Year  Cases Status   
      <dbl>  <dbl> <chr>    
    1  1922 107473 Finalized
    2  1923 164191 Finalized
    3  1924 165418 Finalized
    4  1925 152003 Finalized
    5  1926 202210 Finalized
    6  1927 181411 Finalized

``` r
library(ggplot2)

baseplot <- ggplot(cdc) +
  aes(Year, Cases) +
  geom_line() +
  geom_vline(xintercept = 1946, col="blue")

baseplot
```

![](class19_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q2. Add lines to our previous plot for the 1992 switch to the aP
> vaccine (DTaP), along with the roll-out of “booster shots” in 2005
> (Tdap).

``` r
baseplot +
  geom_vline(xintercept = 1992, col="red") +
  geom_vline(xintercept = 1978, col="darkgreen", lty=2) +
  geom_vline(xintercept = 2005, col="orange")
```

![](class19_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor.

The pertussis field has several hypotheses for the resurgence of
pertussis including (in no particular order):

1.  more sensitive PCR-based testing,
2.  vaccination hesitancy
3.  bacterial evolution (escape from vaccine immunity),
4.  **waning of immunity** in adolescents originally primed as infants
    with the newer aP vaccine as compared to the older wP vaccine.

**N.B. Key Question for the field**:

<u>Why does aP induced protection wane faster than wP induced
protection. What is missing and how can we add it back?</u>

## CMI-PB

The CMI-PB project aims to help answer this big question by making data
about the immune response to Pertussis booster (PB) shots available.

The project website returns data via a JSON foramt API that we can read
with the help of the **jsonlite** package.

I can install this package with `install.packages("jsonlite")`

``` r
library(jsonlite)

subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject",
                     simplifyVector = TRUE)

head(subject)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
    4          4          wP           Male Not Hispanic or Latino Asian
    5          5          wP           Male Not Hispanic or Latino Asian
    6          6          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset
    4    1988-01-01    2016-08-29 2020_dataset
    5    1991-01-01    2016-08-29 2020_dataset
    6    1988-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```


    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```


    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

## Side-note: working with dates

``` r
library(lubridate)

today()
```

    [1] "2026-12-04"

``` r
today() - mdy("05-12-2002")
```

    Time difference of 8972 days

How old is Barry?

``` r
today() - dmy("22-06-1978")
```

    Time difference of 17697 days

``` r
time_length( today() - mdy("05-12-2002"), "years")
```

    [1] 24.564

## Joining multiple tables

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
specimen <- read_json("http://cmi-pb.org/api/v5_1/specimen",
                      simplifyVector = TRUE)

head(specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

To make sense of this data and be able to ask questions that use data
from multiple database tables I need to “merge” or “join” the `subject`
and `specimen` tables together.

``` r
library(dplyr)

meta <- inner_join(subject, specimen)

head(meta)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset specimen_id
    1    1986-01-01    2016-09-12 2020_dataset           1
    2    1986-01-01    2016-09-12 2020_dataset           2
    3    1986-01-01    2016-09-12 2020_dataset           3
    4    1986-01-01    2016-09-12 2020_dataset           4
    5    1986-01-01    2016-09-12 2020_dataset           5
    6    1986-01-01    2016-09-12 2020_dataset           6
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                            1                             1         Blood
    3                            3                             3         Blood
    4                            7                             7         Blood
    5                           11                            14         Blood
    6                           32                            30         Blood
      visit
    1     1
    2     2
    3     3
    4     4
    5     5
    6     6

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
titer <- read_json("http://cmi-pb.org/api/v5_1/plasma_ab_titer",
                   simplifyVector = TRUE)

abdata <- inner_join(meta, titer)
dim(abdata)
```

    [1] 61956    20

``` r
head(abdata)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset specimen_id
    1    1986-01-01    2016-09-12 2020_dataset           1
    2    1986-01-01    2016-09-12 2020_dataset           1
    3    1986-01-01    2016-09-12 2020_dataset           1
    4    1986-01-01    2016-09-12 2020_dataset           1
    5    1986-01-01    2016-09-12 2020_dataset           1
    6    1986-01-01    2016-09-12 2020_dataset           1
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                           -3                             0         Blood
    3                           -3                             0         Blood
    4                           -3                             0         Blood
    5                           -3                             0         Blood
    6                           -3                             0         Blood
      visit isotype is_antigen_specific antigen        MFI MFI_normalised  unit
    1     1     IgE               FALSE   Total 1110.21154       2.493425 UG/ML
    2     1     IgE               FALSE   Total 2708.91616       2.493425 IU/ML
    3     1     IgG                TRUE      PT   68.56614       3.736992 IU/ML
    4     1     IgG                TRUE     PRN  332.12718       2.602350 IU/ML
    5     1     IgG                TRUE     FHA 1887.12263      34.050956 IU/ML
    6     1     IgE                TRUE     ACT    0.10000       1.000000 IU/ML
      lower_limit_of_detection
    1                 2.096133
    2                29.170000
    3                 0.530000
    4                 6.205949
    5                 4.679535
    6                 2.816431

> Q. How many isotypes are in the dataset?

``` r
table(abdata$isotype)
```


      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

> Q. How many different antigens?

``` r
table(abdata$antigen)
```


        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

> Q. Make a quick boxplot of MFI_normalized vs antigen

``` r
ggplot(abdata) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-18-1.png)

## Focus on IgG only

``` r
igg <- abdata |>
  filter(isotype == "IgG")
```

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-20-1.png)

> Q. Is there any obvious difference between aP and wP folks?

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-21-1.png)

There is no clear difference at this level of detail for aP and wP
subjects…

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(infancy_vac), nrow=2)
```

![](class19_files/figure-commonmark/unnamed-chunk-22-1.png)

What about over time - we can facet by `visit`:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(visit), nrow=2) +
  xlim(c(0, 45))
```

![](class19_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like.

Below I picked a “control” antigen (“OVA”, that is not in our vaccines)
and a clear antigen of interest (“FIM2/3”, one of the key virulence
factors produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("OVA", "PT", "FIM2/3", "FHA")) |>
  ggplot() +
    aes(MFI_normalised, antigen, col=infancy_vac) +
    geom_boxplot() +
    xlim(c(0,45)) +
    facet_wrap(vars(visit))
```

![](class19_files/figure-commonmark/unnamed-chunk-24-1.png)

Lets finish this section by looking at the 2021 dataset IgG PT antigen
levels time-course:

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="IgG PT levels over time",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](class19_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q. Add a trend line with `geom_smooth()` for both aP and wP subjects?

Key larger scale questions:

- Is RNA-Seq expression levels predictive of Ab titers?
- What differentiates aP vs. wP primed individuals?
- What about decades after their first immunization? Do you know?
