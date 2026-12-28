# Automatically pin all actions to their expected hashes in your GitHub workflows

Automatically pin all actions to their expected hashes in your GitHub
workflows

## Usage

``` r
pin(
  workflows = ".github/workflows",
  include_official = FALSE,
  write = FALSE,
  verbose = TRUE
)

pin_update(
  workflows = ".github/workflows",
  bump = "major",
  write = FALSE,
  verbose = TRUE
)
```

## Arguments

- workflows:

  the directory to your github workflows

- include_official:

  when `TRUE`, official github action workflows will also be pinned.
  Defaults to `FALSE`, meaning that the official workflows will continue
  to use tags

- write:

  When `TRUE`, the workflows will be overwritten. Defaults to `FALSE`

- verbose:

  when `TRUE` (default), write out progress for each file. Set to
  `FALSE` to suppress all but error messages

- bump:

  what to bump across actions. Defaults to "major".

## Value

nothing. Used for its side-effect

## Examples

``` r
if (FALSE) { # requireNamespace("withr", silently = TRUE)
tmp <- withr::local_tempdir()
workflows <- fs::path(tmp, ".github", "workflows")
fs::dir_copy(system.file("workflows", package = "pinsha"), workflows)
withr::with_dir(tmp, pin_find_actions(".github/workflows"))
withr::with_dir(tmp, pin(write = TRUE))
withr::with_dir(tmp, pin_find_actions(".github/workflows"))
}
```
