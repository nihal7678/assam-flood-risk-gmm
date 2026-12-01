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

## Data and how to run

The rainfall data download automatically. The GloFAS discharge files must be downloaded
manually first.

1. **IMD rainfall:** notebook `02_rain.ipynb` downloads it with the `imdlib` package
   (internet needed).
2. **GloFAS discharge (manual):** download GloFAS v4.0 historical river discharge
   (daily mean, NetCDF) for June to September, 2015 to 2024, for the Assam area
   (about lat 23.9 to 28.6, lon 89.4 to 96.6) from the Copernicus Emergency Management
   Service GloFAS download page (free account needed). Save the files in the folder that
   `05_discharge.ipynb` reads from, then run that notebook.
3. Run the notebooks in order, 01 to 07.

Note: one cell in `07_modelling.ipynb` reads `data/final/control_sample_key.csv`, which is
not included. It is the answer sheet for a manual verification check done by the team.
Skip that cell to reproduce the main results.

## Data sources and credits
IMD gridded rainfall; Copernicus/ECMWF GloFAS v4.0; OpenStreetMap contributors (ODbL);
IFI-Impacts for the flooded-area reference.

Team project with Md Tasleemuddin and Shaik Asif Roshan.