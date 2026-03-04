# Quick Checklist for Reviewing DP submission

Use this code and checklist when reviewing a submission to the **GeoLocator Data Package Zenodo community**.

```r
library(GeoLocatoR)
library(GeoPressureR)
library(zen4R)
library(tidyverse)
library(httr2)
library(glue)
token <- keyring::key_get(service = "ZENODO_PAT")

# Enter the correct record id to check
rec_id <- "18467383"

# Load Zenodo record
z <- request(glue("https://zenodo.org/api/records/{rec_id}/draft")) |>
    req_headers(Authorization = paste("Bearer", token)) |>
    req_perform() |>
    resp_body_json(simplifyVector = TRUE)

# Download files
zip_path <- tempfile(fileext = ".zip")
request(z$links$archive) |>
    req_headers(Authorization = paste("Bearer", token)) |>
    req_perform(path = zip_path)
unzip(zip_path, exdir = dirname(zip_path))

# Read the file provided
pkg <- read_gldp(file.path(dirname(zip_path), "datapackage.json"))

# Validate the file
validate_gldp(pkg)

# Check plot
plot(pkg, "coverage")
plot(pkg, "ring")
plot(pkg, "map")


## Check metadata
startsWith(pkg$title, "GeoLocator Data Package:")

pkg$title == z$title

pkg$id == glue("https://doi.org/10.5281/zenodo.{z$conceptrecid}")

z$metadata$custom$`code:codeRepository`

glimpse(pkg$contributors)
z$metadata$creators

pkg$description
z$metadata$description

```

## 1. Technical validation

- [x] `validate_gldp()` passes with no errors

## 2. Visual sanity check

- [x] Coverage plot looks plausible
- [x] Rings and tags correctly associated
- [x] Map trajectories geographically plausible

## 3. Zenodo metadata

- [x] `title` starts with **"GeoLocator Data Package:"**
- [x] `id` is the concept DOI (not the versioned one)
- [x] Zenodo metadata consistent with `datapackage.json`
- [x] Contributors listed with roles when possible
- [x] Publications linked via **Zenodo Related Identifiers**

## 4. GitHub repository

- [x] GeoPressureTemplate repository link provided
- [x] Zenodo badge present in GitHub README
- [x] Zenodo description and GitHub README aligned
- [x] GitHub `DESCRIPTION` file updated
- [x] Final interim file updated if applicable

## 5. Embargo and contact information

- [x] Embargo duration justified
- [ ] placeholder