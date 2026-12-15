# Future Data Center Forecast | Site Selection

A geospatial modeling capstone that ranks potential data center locations to help a U.S. electric utility prioritize site investigation before making infrastructure investments.

📍 University of Minnesota · Carlson School of Management · MS in Business Analytics

## Project Overview

Early-stage site screening requires comparing many locations on a consistent basis. Our team compared rules-based scoring with machine-learning approaches, using geographic and infrastructure data to assess the relative potential of candidate locations.

## My Contribution

- Translated geographic and infrastructure data into model features for candidate-site evaluation.
- Worked with the team to compare rules-based scoring and machine-learning approaches, and used XGBoost to estimate relative site potential.
- Contributed to a repeatable data-processing and scoring workflow that allows candidate locations to be re-ranked when inputs change.

## Deliverables and Decision Use

The team delivered candidate-site scores and a repeatable workflow. The rankings can help prioritize follow-up site investigation and identify potential customer opportunities. They do not predict whether a site will be built or replace engineering and commercial due diligence.

## Tools & Methods

| Layer | Tools or methods |
| --- | --- |
| Data preparation | Python · geospatial data processing · feature engineering |
| Modeling | Rules-based scoring · XGBoost |
| Handoff | Repeatable data-processing and scoring workflow |

## Repository Scope

This repository contains an anonymized overview and one standalone feature-engineering example. It does not include the full site-selection model, site-level scores, or client deliverables.

### Public-data example: eGRID emissions intensity

The [example notebook](egrid_emissions_example.ipynb) joins EPA subregion boundaries with 2023 CO₂ emissions rates and converts them to a GeoTIFF. Install the packages in [requirements.txt](requirements.txt) in your Jupyter environment, then run the notebook from the repository root.

The [original EPA workbook](egrid_data/egrid2023_data.xlsx) is included. The larger [EPA subregion shapefile](https://www.epa.gov/egrid/egrid-mapping-files) is downloaded by the notebook if needed. The EPA describes [eGRID data as public domain](https://www.epa.gov/egrid/frequent-questions-about-egrid). No generated raster is committed.
