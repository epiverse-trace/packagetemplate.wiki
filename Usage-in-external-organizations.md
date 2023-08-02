We're interested in hearing about you if you're using this template in our own organization. Please open a ['Show and Tell' discussion thread](https://github.com/epiverse-trace/packagetemplate/discussions/categories/show-and-tell) if you do!


***

## Note to maintainers

Usage of this template can be measured with the following function:

```r
identify_repos_from_template <- function(
    organization = "epiverse-trace", 
    template = "epiverse-trace/packagetemplate"
  ) {

  gh::gh("/orgs/{org}/repos", org = organization, per_page = 100, page = Inf) |>
    purrr::map(\(x) gh::gh("/repos/{repo}", repo = x$full_name)) |> 
    purrr::keep(\(x) identical(x$template_repository$full_name, template)) |> 
    purrr::map("full_name")

}
```