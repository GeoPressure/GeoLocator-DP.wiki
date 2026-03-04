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

* ✅ `validate_gldp()` passes with no errors

## 2. Visual sanity check

* ✅ Coverage plot looks plausible
* ✅ Rings and tags correctly associated
* ✅ Map trajectories geographically plausible

## 3. Zenodo metadata

* ✅ `title` starts with **"GeoLocator Data Package:"**
* ✅ `id` is the concept DOI (not the versioned one)
* ✅ Zenodo metadata consistent with `datapackage.json`
* ✅ Contributors listed with roles when possible
* ✅ Publications linked via **Zenodo Related Identifiers**

## 4. GitHub repository

* ✅ GeoPressureTemplate repository link provided
* ✅ Zenodo badge present in GitHub README
* ✅ Zenodo description and GitHub README aligned
* ✅ GitHub `DESCRIPTION` file updated
* ✅ Final interim file updated if applicable

## 5. Embargo and contact information

* ✅ Embargo duration justified
* ❌