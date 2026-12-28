# Pin an individual action to its corresponding SHA

Pin an individual action to its corresponding SHA

## Usage

``` r
pin_action(action = "r-lib/actions/check-r-package@v2")

update_action(action = "r-lib/actions/check-r-package@v2", bump = NULL)
```

## Arguments

- action:

  the action written with github syntax that contains at least the
  github user, repo, and tag

- bump:

  the version to bump. If this is NULL (default), it uses the parsed
  version string from the file itself, which can be useful if you want
  to modify a single action by editing the file and then running
  [`update()`](https://rdrr.io/r/stats/update.html). Otherwise, you can
  either specify a numeric version or use one of the following:

  - major: the latest version on github

  - minor: the latest minor version on github with the same major
    version

  - patch: the latest patch version

## Value

the same action with an SHA and a comment that indicates the tag the sha
belongs to (this may be different than the tag if you use a floating
tag)

## Examples

``` r
# pin a specific release
pin_action("r-lib/actions/check-r-package@v2")
#> [1] "r-lib/actions/check-r-package@1e03434f9fdf4224c0fdecbfa86c12cc9505979a #v2.14.1"
# pin the latest release
pin_action("docker/login-action")
#> [1] "docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 #v4.8.0"
if (FALSE) { # \dontrun{
tt <- "r-lib/actions/setup-tinytex@bd49c52ffe281809afa6f0fecbf37483c5dd0b93 #v2.11.3"
update_action(tt, bump = "patch")
update_action(tt, bump = "minor")
update_action(tt, bump = "2.14.1")
} # }
```
