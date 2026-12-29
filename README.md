

<!-- README.md is generated from README.qmd. Please edit that file -->

# ggsegKong <img src="man/figures/logo.png" align="right" height="138.5" />

<!-- badges: start -->

[![R-CMD-check](https://github.com/ggsegverse/ggsegKong/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/ggsegverse/ggsegKong/actions/workflows/R-CMD-check.yaml)
[![r-universe](https://ggsegverse.r-universe.dev/badges/ggsegKong.png)](https://ggsegverse.r-universe.dev/ggsegKong)
<!-- badges: end -->

Kong cortical parcellation atlases for the ggsegverse. Includes the Kong
2019 individual-specific parcellation and Kong 2022 multi-resolution
parcellations (100-1000 parcels).

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r
options(
  repos = c(
    ggsegverse = "https://ggsegverse.r-universe.dev",
    CRAN = "https://cloud.r-project.org"
  )
)

install.packages("ggsegKong")
```

You can install this package from [GitHub](https://github.com/) with:

``` r
# install.packages("pak")
pak::pak("ggsegverse/ggsegKong")
```

## Kong 2019

``` r
library(ggseg)
library(ggseg.formats)
library(ggsegKong)

plot(kong2019())
```

<img src="man/figures/README-kong2019-1.png" style="width:100.0%" />

## Kong 2022

comes in variants of 100 - 1000.

``` r
plot(kong2022_400())
```

<img src="man/figures/README-kong2022-400-1.png" style="width:100.0%" />

## Data source

Kong R, Li J, Orban C, Sabuncu MR, Liu H, Schaefer A, Sun N, Zuo XN,
Holmes AJ, Eickhoff SB, & Yeo BTT (2019). Spatial topography of
individual- specific cortical networks predicts human cognition,
personality, and emotion. *Cerebral Cortex*, 29(6), 2533-2551.

Kong R, Yang Q, Gordon E, et al. (2022). Individual-specific areal-level
parcellations improve functional connectivity prediction of behavior.
*Cerebral Cortex*, 31(10), 4477-4500.
