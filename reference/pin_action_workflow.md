# Pin a third-party action in a workflow

Pin a third-party action in a workflow

## Usage

``` r
pin_action_workflow(
  action = "r-lib/actions/check-r-package@v2",
  replacement = NULL,
  workflow = ".github/workflows/R-CMD-check.yaml",
  write = FALSE
)
```

## Arguments

- action:

  the action written with github syntax that contains at least the
  github user, repo, and tag

- replacement:

  (optional) the replacement for the particular action. If this is not
  provided (default), [`pin_action()`](pin_action.md) will be used to
  find the replacement

- workflow:

  the path to a github workflow file

- write:

  if `TRUE`, the workflow file will be overwritten. Defaults to `FALSE`,
  which leaves the workflow file intact

## Value

a character vector of the workflow file with the actions replaced.

## Examples

``` r
if (FALSE) { # requireNamespace("withr", silently = TRUE)
pkgdown <- withr::local_tempdir()
fs::file_copy(system.file("workflows", "pkgdown.yaml", package = "pinsha"), pkgdown)
actions <- pin_find_actions(pkgdown)
actions
for (action in actions) pin_action_workflow(action, workflow = pkgdown, write = TRUE)
pin_find_actions(pkgdown)
}
```
