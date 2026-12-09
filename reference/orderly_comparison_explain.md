# Print the details of a packet comparison.

This function allows to select what part of the packet to compare, and
in how much details.

## Usage

``` r
orderly_comparison_explain(cmp, attributes = NULL, verbose = FALSE)
```

## Arguments

- cmp:

  An orderly_comparison object, as returned by
  [`orderly_compare_packets()`](https://mrc-ide.github.io/orderly/reference/orderly_compare_packets.md).

- attributes:

  A character vector of attributes to include in the comparison. The
  values are keys of the packets' metadata, such as `parameters` or
  `files`. If NULL, the default, all attributes are compared, except
  those that differ in trivial way (i.e., `id` and `time`).

- verbose:

  Control over how much information is printed. It can either be a
  logical, or a character scalar `silent` or `summary`.

## Value

Invisibly, a logical indicating whether the packets are equivalent, up
to the given attributes.

## Examples

``` r
path <- orderly_example()
#> ✔ Created orderly root at '/tmp/RtmptbYNgi/orderly_ex_1deee8d41a2'
id1 <- orderly_run("parameters", list(max_cyl = 6), root = path)
#> ℹ Starting packet 'parameters' `20261209-164832-6b95b599` at 2026-12-09 16:48:32.424904
#> ℹ Parameters:
#> • max_cyl: 6
#> > # This declares that this orderly report accepts one parameter
#> > # 'max_cyl' with no default (i.e., it is required).
#> > pars <- orderly_parameters(max_cyl = NULL)
#> > orderly_artefact("data.rds", description = "Final data")
#> > # We can use the parameter by subsetting 'pars'; unlike regular R
#> > # lists you will get an error if you try and access a non-existent
#> > # element.
#> > data <- mtcars[mtcars$cyl <= pars$max_cyl, ]
#> > saveRDS(data, "data.rds")
#> ✔ Finished running parameters.R
#> ℹ Finished 20261209-164832-6b95b599 at 2026-12-09 16:48:32.45681 (0.03190613 secs)
id2 <- orderly_run("parameters", list(max_cyl = 4), root = path)
#> ℹ Starting packet 'parameters' `20261209-164832-7a5cca5d` at 2026-12-09 16:48:32.48267
#> ℹ Parameters:
#> • max_cyl: 4
#> > # This declares that this orderly report accepts one parameter
#> > # 'max_cyl' with no default (i.e., it is required).
#> > pars <- orderly_parameters(max_cyl = NULL)
#> > orderly_artefact("data.rds", description = "Final data")
#> > # We can use the parameter by subsetting 'pars'; unlike regular R
#> > # lists you will get an error if you try and access a non-existent
#> > # element.
#> > data <- mtcars[mtcars$cyl <= pars$max_cyl, ]
#> > saveRDS(data, "data.rds")
#> ✔ Finished running parameters.R
#> ℹ Finished 20261209-164832-7a5cca5d at 2026-12-09 16:48:32.515829 (0.03315902 secs)
cmp <- orderly_compare_packets(id1, id2, root = path)

orderly_comparison_explain(cmp)
#> ℹ Comparing packets 20261209-164832-6b95b599 and 20261209-164832-7a5cca5d...
#> ℹ Comparing attribute `parameters`
#> < 20261209-164832-6b95b599$parameters
#> > 20261209-164832-7a5cca5d$parameters
#> @@ 1,3 / 1,3 @@  
#>   $max_cyl       
#> < [1] 6          
#> > [1] 4          
#>                  
#> ℹ The following files exist in both packets but have different contents:
#>   • data.rds
#> ℹ Use `orderly_comparison_explain(..., "files", verbose = TRUE)` to compare the files' contents.
orderly_comparison_explain(cmp, verbose = TRUE)
#> ℹ Comparing packets 20261209-164832-6b95b599 and 20261209-164832-7a5cca5d...
#> ℹ Comparing attribute `parameters`
#> < 20261209-164832-6b95b599$parameters
#> > 20261209-164832-7a5cca5d$parameters
#> @@ 1,3 / 1,3 @@  
#>   $max_cyl       
#> < [1] 6          
#> > [1] 4          
#>                  
#> ! The following files differ across packets, but could not be compared as their content is binary:
#>   • data.rds
orderly_comparison_explain(cmp, "parameters", verbose = TRUE)
#> ℹ Comparing packets 20261209-164832-6b95b599 and 20261209-164832-7a5cca5d...
#> ℹ Comparing attribute `parameters`
#> < 20261209-164832-6b95b599$parameters
#> > 20261209-164832-7a5cca5d$parameters
#> @@ 1,3 / 1,3 @@  
#>   $max_cyl       
#> < [1] 6          
#> > [1] 4          
#>                  
```
