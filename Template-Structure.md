<!--
fs::dir_tree(
  "../packagetemplate",
  all = TRUE,
  regexp = "\\.(git|Rproj\\.user)$",
  invert = TRUE
)
-->

Below is the folder structure of the packagetemplate with a short explanation of the function of the different files

```bash
../packagetemplate
├── .Rbuildignore
├── .github/
│   ├── .gitignore
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── PULL_REQUEST_TEMPLATE/
│   │   └── pull_request_template.md
│   └── workflows/                      # Continuous Integration (CI) GitHub Actions workflows
│       ├── R-CMD-check.yaml            # R CMD check CI workflow
│       ├── pkgdown.yaml                # Automatic pkgdown (documentation website) rendering
│       ├── render_readme.yml           # Automatic rendering of README.md from README.Rmd
│       └── test-coverage.yaml          # Automatic computation of the test coverage
├── .gitignore
├── .lintr                              # Settings for lintr static analysis
├── DESCRIPTION
├── LICENSE
├── LICENSE.md
├── NAMESPACE
├── R/
│   └── dev-utils.R                     # Custom bullet points for `usethis::use_release_issue()`
├── README.Rmd
├── README.md
├── _pkgdown.yml                        # pkgdown website settings: 1. Use epiversetheme theme
├── codecov.yml                         # Settings for codecov  
├── inst/
│   └── WORDLIST                        # Custom dictionary for automated spellcheck
├── man/
│   └── figures/
│       └── logo.svg                    # svg template for package hex sticker
└── tests/
    ├── spelling.R
    ├── testthat/
    │   └── setup-options.R             # Settings for get warnings when partial matching is used in tests
    └── testthat.R
```
