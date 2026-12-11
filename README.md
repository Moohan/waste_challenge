
<!-- README.md is generated from README.Rmd. Please edit that file -->
# waste\_challenge

<!-- badges: start -->
[![R build status](https://github.com/Moohan/waste_challenge/workflows/R-CMD-check/badge.svg)](https://github.com/Moohan/waste_challenge/actions) [![shiny-deploy](https://github.com/Moohan/waste_challenge/actions/workflows/shiny-deploy.yaml/badge.svg)](https://github.com/Moohan/waste_challenge/actions/workflows/shiny-deploy.yaml) <!-- badges: end -->

A Shiny dashboard for a February 2022 household waste challenge. It turns recorded bin weights and emptying dates into charts and tables for landfill, recycling and food waste, and shows tips submitted by the participating households.

This is a historical project. [app.R](app.R) starts the golem app, and [R/fct_get_data.R](R/fct_get_data.R) reads the original Google Sheet without authentication. The app cannot show the original data if that sheet is no longer accessible; use a substitute dataset when developing offline.

## Licence

[MIT](LICENSE.md) covers the app code.
