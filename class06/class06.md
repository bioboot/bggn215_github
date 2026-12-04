# Class 06: R functions
Barry

- [Background](#background)
- [A first function](#a-first-function)
- [A DNA sequence generator](#a-dna-sequence-generator)
  - [Optional format switch](#optional-format-switch)
- [Generate Protein](#generate-protein)
  - [Are these sequences unique in
    nature](#are-these-sequences-unique-in-nature)

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- input *arguments* (one or more comma seperated inputs)
- the *body* (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers:

``` r
add <- function(x, y=0) {
  x + y
}
```

We can test it out

``` r
add(x=1, y=100)
```

    [1] 101

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user does not supply
one (like our `y` input above).

What if I wanted to run our `add()` function on three inputs?

``` r
add <- function(x, y=0, z=0) {
  x + y + z
}
```

``` r
add(1, 100, 10)
```

    [1] 111

**Side-note**: R has the ability to take any number of inputs that you
don’t have to spell out like our `x`, `y` and `z` via `...` called
“dots” or “elipses” input argument.

``` r
add_silly <- function(x, y=0, z=0) {
  ans <- x + y + z
  x
  return(ans)
}
```

``` r
add_silly(1, 100)
```

    [1] 101

We can explicitly output or **return** a value from a function with the
special function `return()`. It is often a good idea to use this even
though we might not need it.

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specifed length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 6

Let’s make a random di-nucleotide sequence

``` r
sample(c("A","C","G","T"), size=5, replace=TRUE )
```

    [1] "A" "G" "G" "T" "T"

This is our working “snipet” of code that does what we want so lets make
it a function.

``` r
generate_dna <- function(seqlength=25) {
  sample(c("A","C","G","T"), size=seqlength, replace=TRUE )
}
```

``` r
generate_dna(6)
```

    [1] "C" "C" "T" "A" "C" "G"

``` r
x <- generate_dna(6)
x
```

    [1] "G" "G" "A" "G" "T" "C"

### Optional format switch

At the minute our lovely function returns sequences like this “G” “G”
“T” “G” “G” “T” i.e. a multi element character vector with one
nucleotide per element of the vector.

We may want it to look like this “GGTGGT”, which will likely be more
useful.

A base R function that might help us here is `paste()`

``` r
paste( c("A","G","T"), collapse = "" )
```

    [1] "AGT"

``` r
generate_dna <- function(seqlength=25) {
  n <- sample(c("A","C","G","T"), size=seqlength, replace=TRUE )
  paste(n, collapse="")
}
```

``` r
generate_dna()
```

    [1] "AAGCAAAAACCCCCGACGCGGTGTT"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument…

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
  
  n <- sample(c("A","C","G","T"), size=seqlength, replace=TRUE )
  cat("Hello...")
  
  if(fasta) {
    cat("...is it me your looking for...")
    n <- paste(n, collapse="")
  }

  return(n)
}
```

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello......is it me your looking for...

``` r
x
```

    [1] "CATGTT"

``` r
x <- generate_dna(6, fasta=FALSE)
```

    Hello...

We want FASTA format like the rest of the world uses

> len6 AGTCAT

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
  
  n <- sample(c("A","C","G","T"), size=seqlength, replace=TRUE )

  if(fasta) {
    id <- paste(">len", seqlength, sep="")
    n <- paste(n, collapse="")

    cat(id, n, sep = "\n")
  }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    CCGTTT

## Generate Protein

> Q. Write a function called `generate_protein()` that makes random
> peptide sequences of a user specifed length in FASTA foramt?

``` r
generate_protein <- function(seqlength=25, fasta=TRUE) {

  aa <- c("S", "R", "L", "P", "T", "A", "V", "G", "I", "F", 
          "Y", "C", "H", "Q", "N", "K", "D", "E", "M", "W")
  
  n <- sample(aa, size=seqlength, replace=TRUE )

  if(fasta) {
    id <- paste(">len", seqlength, sep="")
    n <- paste(n, collapse="")

    cat(id, n, sep = "\n")
  }
  return(n)
}
```

``` r
x <- generate_protein()
```

    >len25
    EEMFPDEGNELPHMYIGRQKLTDSQ

> Q. Use our new `genertate_protein()` function to make a series of
> random protein sequences ranging from 6 to 13 amino acids in length

``` r
x <- generate_protein(6)
```

    >len6
    PVNSVE

``` r
x <- generate_protein(7)
```

    >len7
    PQPGVWK

``` r
x <- generate_protein(8)
```

    >len8
    NFDQAQFH

``` r
for(i in 6:13) {
  x <- generate_protein(i)
}
```

    >len6
    TVGNNP
    >len7
    YFLLEHF
    >len8
    EYLCRIKM
    >len9
    ATEGRFRFH
    >len10
    CAFFYRSHLP
    >len11
    LMCCFSIGPNR
    >len12
    QRECNCVNYDGI
    >len13
    YQLIWFAMAHHSA

Another very R specific way to do this is with the `sapply()` function:

``` r
x <- sapply(6:13, generate_protein)
```

    >len6
    RQREDT
    >len7
    YSQDCIA
    >len8
    SGLSCDFL
    >len9
    TNNNFAMVH
    >len10
    WEFFHGQLTC
    >len11
    ITNNSWCCFHG
    >len12
    FLPGPWKRHMVS
    >len13
    FHGQPAKDWGLEH

### Are these sequences unique in nature

> Q. Are these sequences quique in Nature. To test this we will BLASTp
> all of them against the NR database.

| Length | %Cov | %Ide | Unique |
|--------|------|------|--------|
| 6      | 100  | 100  | No     |
| 7      | 100  | 100  | No     |
| 8      | 100  | 100  | No     |
| 9      | 100  | 88   | Yes    |
| 10     | 90   | 82   | Yes    |
| 11     | 91   | 90   | Yes    |
