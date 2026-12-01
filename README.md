# Flood Risk Classification for Assam Districts

Can unsupervised learning on rainfall and river discharge identify district-seasons
with extreme flood-producing conditions in Assam?

## Summary
- 330 rows: 33 districts x 10 monsoon seasons (Jun-Sep, 2015-2024)
- Data: IMD gridded rainfall (0.25 deg), GloFAS v4.0 modelled discharge, OpenStreetMap district boundaries
- Six features (rainfall totals and extremes, discharge peak, duration and rise relative to each district)
- Model: Gaussian Mixture Model (K-means cross-check, BIC for selection)
- Result: 112 extreme-condition district-seasons; 67 stable across 7 model variants

## Limitations
No ground-truth flood labels, so results are not validated. Discharge is modelled, not
measured. Only 10 seasons. The district map does not reproduce static flooded-area data;
it indicates recurring extreme rain and river conditions, not flood risk.

## How to run
Run the notebooks in order (01 to 07). Notebooks 02 and 05 download IMD and GloFAS data
and need internet (GloFAS needs a free Copernicus CDS account and API key).

## Data sources and credits
IMD gridded rainfall; Copernicus/ECMWF GloFAS v4.0; OpenStreetMap contributors (ODbL);
IFI-Impacts for the flooded-area reference.

Team project with Md Tasleemuddin and Shaik Asif Roshan.