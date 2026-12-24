# ProjetRPackage

> **Agro-climatic indicators and crop yield analysis in R**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

A small R package of tools for agricultural data science:

- **NDVI**: compute the Normalized Difference Vegetation Index from near-infrared and red bands, and classify it into vegetation classes;
- **Reference evapotranspiration (ETo)**: daily ETo with the FAO-56 Penman–Monteith method;
- **Yield analysis**: descriptive statistics and outlier detection (z-score) for crop yield data.

## Installation

```r
# install.packages("remotes")
remotes::install_github("Iman1797/ProjetRPackage")
```

## Examples

```r
library(ProjetRPackage)

# NDVI of a few pixels, then vegetation classes
ndvi <- calc_ndvi(nir = c(0.8, 0.3, 0.05, 0.6), red = c(0.1, 0.2, 0.04, 0.15))
classifier_ndvi(ndvi)

# Daily reference evapotranspiration (FAO-56)
calc_eto(tmax = 32, tmin = 18, solar_rad = 22, wind_speed = 2,
         humidity = 45, altitude = 500)

# Wheat yield summary with outlier detection (t/ha)
ble <- c(3.2, 4.1, 3.8, 4.5, 2.1, 3.9, 4.2, 8.9, 3.7, 4.0)
res <- analyser_rendement(ble, culture = "Soft wheat")
res$stats
res$outliers
```

## Functions

| Function | Purpose |
|---|---|
| `calc_ndvi()` | NDVI from NIR and red reflectance |
| `classifier_ndvi()` | Classify NDVI values (water, bare soil, sparse, moderate, dense vegetation) |
| `calc_eto()` | Daily reference evapotranspiration, simplified FAO-56 Penman–Monteith |
| `analyser_rendement()` | Yield statistics and z-score outlier detection |

Function names and documentation are in French, as the package was first written for a French-language course.

## Notes

- `calc_eto()` is a simplified version of FAO-56: the radiation input is used directly as net radiation (Rn), and the soil heat flux G is set to 0 at the daily time step.
- The example dataset `climat_exemple` (365 days of weather data) is **simulated**, for demonstration only.

## Tests

Unit tests are written with **testthat** (`tests/testthat/`):

```r
devtools::test()
```

## Context

Developed as part of the *Introduction to R* course at the Institut Agronomique et Vétérinaire Hassan II, Rabat, Morocco.

## Reference

Allen, R.G., Pereira, L.S., Raes, D., Smith, M. (1998). *Crop evapotranspiration: Guidelines for computing crop water requirements*. FAO Irrigation and Drainage Paper 56. FAO, Rome.

## License

MIT © 2026 Imane Amamou. See [LICENSE](LICENSE).
