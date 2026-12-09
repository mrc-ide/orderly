# Prune orphan packet metadata

Prune orphan packets from your metadata store. This function can be used
to remove references to packets that are no longer reachable; this could
have happened because you deleted a packet manually from the archive and
ran
[`orderly_validate_archive()`](https://mrc-ide.github.io/orderly/reference/orderly_validate_archive.md)
or because you removed a location.

## Usage

``` r
orderly_prune_orphans(root = NULL)
```

## Arguments

- root:

  The path to the root directory, or `NULL` (the default) to search for
  one from the current working directory. This function does not require
  that the directory is configured for orderly, and can be any `outpack`
  root (see
  [`orderly_init()`](https://mrc-ide.github.io/orderly/reference/orderly_init.md)
  for details).

## Value

Invisibly, a character vector of orphaned packet ids

## Details

If an orphan packet is not used anywhere, then we can easily drop it -
it's as if it never existed. If it is referenced by metadata that you
know about from elsewhere but not locally, then that is a problem for
the upstream location (and one that should not happen). If you have
referenced it in a packet that you have run locally, the the metadata is
not deleted.

We expose this function mostly for users who want to expunge permanently
any reference to previously run packets. We hope that there should never
need to really be a reason to run it.

## Examples

``` r
# The same example as orderly_validate_archive; a corrupted
# archive due to the local deletion of a file
# Start with an archive containing 4 simple packets
path <- orderly_example()
#> ✔ Created orderly root at '/tmp/RtmptbYNgi/orderly_ex_1dee36010843'
ids <- vapply(1:4, function(i) orderly_run("data", root = path), "")
#> ℹ Starting packet 'data' `20261209-164845-a90c846e` at 2026-12-09 16:48:45.664864
#> > orderly_description(
#> +   display = "A demo data set")
#> > x <- jitter(1:30)
#> > y <- 0.4 * x + 5 + rnorm(length(x), sd = 2)
#> > d <- data.frame(x, y)
#> > orderly_artefact("data.rds", description = "A synthetic dataset")
#> > saveRDS(d, "data.rds")
#> ✔ Finished running data.R
#> ℹ Finished 20261209-164845-a90c846e at 2026-12-09 16:48:45.707379 (0.0425148 secs)
#> ℹ Starting packet 'data' `20261209-164845-ba4f6eac` at 2026-12-09 16:48:45.732199
#> > orderly_description(
#> +   display = "A demo data set")
#> > x <- jitter(1:30)
#> > y <- 0.4 * x + 5 + rnorm(length(x), sd = 2)
#> > d <- data.frame(x, y)
#> > orderly_artefact("data.rds", description = "A synthetic dataset")
#> > saveRDS(d, "data.rds")
#> ✔ Finished running data.R
#> ℹ Finished 20261209-164845-ba4f6eac at 2026-12-09 16:48:45.759759 (0.02756 secs)
#> ℹ Starting packet 'data' `20261209-164845-c8c20b59` at 2026-12-09 16:48:45.789031
#> > orderly_description(
#> +   display = "A demo data set")
#> > x <- jitter(1:30)
#> > y <- 0.4 * x + 5 + rnorm(length(x), sd = 2)
#> > d <- data.frame(x, y)
#> > orderly_artefact("data.rds", description = "A synthetic dataset")
#> > saveRDS(d, "data.rds")
#> ✔ Finished running data.R
#> ℹ Finished 20261209-164845-c8c20b59 at 2026-12-09 16:48:45.818737 (0.02970552 secs)
#> ℹ Starting packet 'data' `20261209-164845-d86c895c` at 2026-12-09 16:48:45.850505
#> > orderly_description(
#> +   display = "A demo data set")
#> > x <- jitter(1:30)
#> > y <- 0.4 * x + 5 + rnorm(length(x), sd = 2)
#> > d <- data.frame(x, y)
#> > orderly_artefact("data.rds", description = "A synthetic dataset")
#> > saveRDS(d, "data.rds")
#> ✔ Finished running data.R
#> ℹ Finished 20261209-164845-d86c895c at 2026-12-09 16:48:45.896801 (0.0462966 secs)
fs::file_delete(file.path(path, "archive", "data", ids[[3]], "data.rds"))

# Validate the archive ands orphan corrupt packets:
orderly_validate_archive(action = "orphan", root = path)
#> ✔ 20261209-164845-a90c846e (data) is valid
#> ✔ 20261209-164845-ba4f6eac (data) is valid
#> ✖ 20261209-164845-c8c20b59 (data) is invalid due to its files
#> ✔ 20261209-164845-d86c895c (data) is valid

# Prune our orphans:
orderly_prune_orphans(root = path)
#> ℹ Pruning 1 orphan packet
```
