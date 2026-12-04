# Class 08: Breast Cancer Mini-Project
Barry

- [Background](#background)
- [Data Import](#data-import)
- [Exploratory Analysis](#exploratory-analysis)
- [Principal Component Analysis
  (PCA)](#principal-component-analysis-pca)
- [Clustering](#clustering)
- [Combining methods](#combining-methods)
- [Predicting](#predicting)

## Background

The goal of this mini-project is for you to explore a complete analysis
using the unsupervised learning methods covered in class.

Today we will analyze a biopsy data-set from fine needle aspirations
(FNA) of breast mass.

## Data Import

This data is made available as a CSV file for download. We can read it
with `read.csv()`:

``` r
wisc.df <- read.csv("WisconsinCancer.csv", row.names=1)
```

Here we remove the first `diagnosis` column from the data that we will
actually analyze and store it as a wee vector for later.

``` r
diagnosis <- wisc.df$diagnosis
wisc.data <- wisc.df[,-1]
```

## Exploratory Analysis

> Q1. How many observations are in this dataset?

``` r
nrow(wisc.data)
```

    [1] 569

> Q2. How many of the observations have a malignant diagnosis?

``` r
sum(wisc.df$diagnosis == "M")
```

    [1] 212

``` r
table(wisc.df$diagnosis)
```


      B   M 
    357 212 

> Q3. How many variables/features in the data are suffixed with \_mean?

``` r
length( grep("_mean", colnames(wisc.data)) )
```

    [1] 10

## Principal Component Analysis (PCA)

The main function for PCA in base R is called `prcomp()`

We need to scale our data before PCA and we can do this by setting the
`scale=TRUE` input argument:

``` r
wisc.pr <- prcomp(wisc.data, scale=T)
```

``` r
summary(wisc.pr)
```

    Importance of components:
                              PC1    PC2     PC3     PC4     PC5     PC6     PC7
    Standard deviation     3.6444 2.3857 1.67867 1.40735 1.28403 1.09880 0.82172
    Proportion of Variance 0.4427 0.1897 0.09393 0.06602 0.05496 0.04025 0.02251
    Cumulative Proportion  0.4427 0.6324 0.72636 0.79239 0.84734 0.88759 0.91010
                               PC8    PC9    PC10   PC11    PC12    PC13    PC14
    Standard deviation     0.69037 0.6457 0.59219 0.5421 0.51104 0.49128 0.39624
    Proportion of Variance 0.01589 0.0139 0.01169 0.0098 0.00871 0.00805 0.00523
    Cumulative Proportion  0.92598 0.9399 0.95157 0.9614 0.97007 0.97812 0.98335
                              PC15    PC16    PC17    PC18    PC19    PC20   PC21
    Standard deviation     0.30681 0.28260 0.24372 0.22939 0.22244 0.17652 0.1731
    Proportion of Variance 0.00314 0.00266 0.00198 0.00175 0.00165 0.00104 0.0010
    Cumulative Proportion  0.98649 0.98915 0.99113 0.99288 0.99453 0.99557 0.9966
                              PC22    PC23   PC24    PC25    PC26    PC27    PC28
    Standard deviation     0.16565 0.15602 0.1344 0.12442 0.09043 0.08307 0.03987
    Proportion of Variance 0.00091 0.00081 0.0006 0.00052 0.00027 0.00023 0.00005
    Cumulative Proportion  0.99749 0.99830 0.9989 0.99942 0.99969 0.99992 0.99997
                              PC29    PC30
    Standard deviation     0.02736 0.01153
    Proportion of Variance 0.00002 0.00000
    Cumulative Proportion  1.00000 1.00000

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.4.3

``` r
ggplot(wisc.pr$x) +
  aes(PC1, PC2, col=diagnosis) +
  geom_point()
```

![](class08_files/figure-commonmark/unnamed-chunk-10-1.png)

## Clustering

Regular Hierarchical Clustering on the original data is really not
helpful…

``` r
d <- dist(scale(wisc.data))
wisc.hc <- hclust(d)
plot(wisc.hc)
```

![](class08_files/figure-commonmark/unnamed-chunk-11-1.png)

## Combining methods

So far we have tried PCA and hierarchical clustering separately. Now
let’s combine them: cluster on the PC scores instead of the original 30
features.

Why might this help? PCA focuses on the directions of greatest
variance—potentially giving the clustering algorithm a cleaner signal to
work with.

``` r
d <- dist( wisc.pr$x[,1:2] )
wisc.pr.hclust <- hclust(d, method="ward.D2")
plot(wisc.pr.hclust, labels=F)
```

![](class08_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
grps <- cutree(wisc.pr.hclust, k=2)
```

How many do I have in each cluster?

``` r
table(grps)
```

    grps
      1   2 
    195 374 

``` r
table(diagnosis)
```

    diagnosis
      B   M 
    357 212 

We can get a “cross-table” by asking table to look at both vectors:

``` r
table(diagnosis, grps)
```

             grps
    diagnosis   1   2
            B  18 339
            M 177  35

TP: 177 FP: 18 TN: 339 FN: 39

Sensitivity: TP/(TP+FN) Specificity: TN/(TN+FP)

## Predicting
