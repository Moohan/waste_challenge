
<!-- README.md is generated from README.Rmd. Please edit that file -->
# waste\_challenge

<!-- badges: start -->
[![R build status](https://github.com/Moohan/waste_challenge/workflows/R-CMD-check/badge.svg)](https://github.com/Moohan/waste_challenge/actions) [![shiny-deploy](https://github.com/Moohan/waste_challenge/actions/workflows/shiny-deploy.yaml/badge.svg)](https://github.com/Moohan/waste_challenge/actions/workflows/shiny-deploy.yaml) <!-- badges: end -->

A Shiny dashboard for a February 2022 household waste challenge. It turns recorded bin weights and emptying dates into charts and tables for landfill, recycling and food waste, and shows tips submitted by the participating households.

This is a historical project. [app.R](app.R) starts the golem app, and [R/fct_get_data.R](R/fct_get_data.R) reads the original Google Sheet without authentication. The app has no built-in offline mode.

To use synthetic data in a local development copy, remove the `gs4_deauth()` call and the sheet ID from `get_data()`, and replace the `read_sheet(...)` call with `readRDS("test-data.rds")`. Keep the transformations after that call. Put the fixture in the app's working directory. Use a table with `household`, a POSIXct `timestamp`, `tip_of_the_day`, and the six numeric `weight_of_*_kg` columns for landfill waste, plastic recycling, food waste, other recycling, glass recycling and clinical waste. Include `bin_emptied`, `bin_emptied_2` through `bin_emptied_6` in that order, with `Yes` or `No` values. Use fictional households and leave the deployed data source unchanged.

## Licence

[MIT](LICENSE.md) covers the app code.
