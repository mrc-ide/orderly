# Show an example file

Show a file from within one of the examples. This function exists for
use within orderly help files, vignettes and tutorials and is not meant
to form part of your workflows, unless you are doing something very
peculiar.

## Usage

``` r
orderly_example_show(name, file = NULL, example = "demo")
```

## Arguments

- name:

  The name of the report within the example.

- file:

  The name of the file within the report. The default is to show the
  main orderly file (i.e., `<name>.R`)

- example:

  The name of the example to look in. The default `demo` is a sprawling
  set of source designed to show off different orderly features.

## Value

Nothing, called for its side effects only.

## Details

All orderly examples here are runnable, though some will naturally have
some pre-requisites (e.g., using a dependency will require that the
dependency has been run first).

## Examples

``` r
# We use constructions like this in the help, to show off features
# of orderly:
orderly_example_show("data")
#> 
#> ── src/data/data.R ─────────────────────────────────────────────────────────────
#> orderly_description(
#>   display = "A demo data set")
#>  
#> x <- jitter(1:30)
#> y <- 0.4 * x + 5 + rnorm(length(x), sd = 2)
#> d <- data.frame(x, y)
#>  
#> orderly_artefact("data.rds", description = "A synthetic dataset")
#> saveRDS(d, "data.rds")

# You can run this example:
path <- orderly_example()
#> ✔ Created orderly root at '/tmp/RtmptbYNgi/orderly_ex_1dee4034d8d5'
orderly_run("data", root = path)
#> ℹ Starting packet 'data' `20261209-164834-896f42ea` at 2026-12-09 16:48:34.541397
#> > orderly_description(
#> +   display = "A demo data set")
#> > x <- jitter(1:30)
#> > y <- 0.4 * x + 5 + rnorm(length(x), sd = 2)
#> > d <- data.frame(x, y)
#> > orderly_artefact("data.rds", description = "A synthetic dataset")
#> > saveRDS(d, "data.rds")
#> ✔ Finished running data.R
#> ℹ Finished 20261209-164834-896f42ea at 2026-12-09 16:48:34.570814 (0.02941704 secs)
#> [1] "20261209-164834-896f42ea"
```
