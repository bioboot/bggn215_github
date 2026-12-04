# Class 09: Structural Bioinformatics (pt 1.)
Barry

## Background

The [PDB database](https://www.rcsb.org) is the main repository of
biomolecular data:

We can “scrape” the PDB statistics data from
https://www.rcsb.org/statistics/summary with the **datapasta** package.

``` r
pdb
```

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184948 25926 12907         365              232
    2 Protein/Oligosaccharide  10729  4048    34           8               11
    3              Protein/NA   9345  7539   288          27                8
    4     Nucleic acid (only)   3222   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208433 37888 14869         407              267
      Neutron Other  Total
    1      86    32 224496
    2       1     0  14831
    3       0     0  17207
    4       3     1   5190
    5       0     0    244
    6       0     4     23
    7      90    37 261991

> Q1. What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy?

``` r
total.ind <- pdb$Molecular.Type == "Total"

n.xray <- pdb$Xray[total.ind]
n.em <- pdb$EM[total.ind]
n.total <- pdb$Total[total.ind]


round( n.xray/n.total * 100, 2)
```

    [1] 79.56

``` r
round( n.em/n.total * 100, 2)
```

    [1] 14.46

> Q2. What precent of structures in the PDB are protein?

> Q3. what precent of known protein sequences have a known protein
> structures?

``` r
round(224496/ 149430635 * 100, 2)
```

    [1] 0.15

## Mol-star viewer

An image form Mol-star of HIV-protease (or HIV-PR)

![HIV-PR is a homo-dimer with two chains](1HSG.png)

![The catalytic ASP25 residues and all important active site water in
relation to the inhibitor](1HSG_asp.png)

![Surface display showing active site cavity](1HSG-surf.png)

## Reading structural data in R

We can use the **bio3d package** to work with structural data in R:

``` r
library(bio3d)

hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
hiv
```


     Call:  read.pdb(file = "1hsg")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
head(hiv$atom)
```

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

``` r
library(bio3dview)

view.pdb(hiv)
```

![](class09_files/figure-commonmark/unnamed-chunk-7-1.png)

``` r
asp <- atom.select(hiv, resno=25)

view.pdb(hiv, 
         highlight = asp,
         highlight.style = "spacefill",
         backgroundColor = "pink")
```

![](class09_files/figure-commonmark/unnamed-chunk-8-1.png)

## Predict protein dynamics

Let’s predict the internal dynamics and flexibility of ADK:

``` r
adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.01 seconds.
     Diagonalizing Hessian...   Done in 0.182 seconds.

``` r
plot(m)
```

![](class09_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
mktrj(m, file="adk_dynamics.pdb")
```

``` r
view.nma(m)
```

![](class09_files/figure-commonmark/unnamed-chunk-11-1.png)
