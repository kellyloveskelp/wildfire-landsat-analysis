# Geospatial Anaylsis of Eaton and Palisades Fires

This project utilizes Landsat coverage of the Eaton-Palisades fires in 2025 to identify wildfire burn scars.

### Project Goal

**Use false-color imagery and land-use classification to learn more aout the Eaton and Palisades fires inform future fire management and mitigation.**

## Contents

``` text
wildfire_landsat_analysis 
│   README.md
|   wildfire_landsat_analysis.ipynb
|   .gitignore
│
└── data/
│   ├── land-cover-stats-data
│   │     └── Eaton_Perimeter_20250121
│   │     └── Palisades_Perimeter_20250121
│   └── io-lulc-9-class-labels.csv
│   └── landsat8-2025-02-23-palisades-eaton
```

#### data/

- land-cover-stats-data/Eaton_Perimeter_20250121
  - Shapefile of Eaton Fire extent
- land-cover-stats-data/Palisades_Perimeter_20250121
  - Shapefile of Eaton Fire extent
- landsat8-2025-02-23-palisades-eaton.nc
  - netCDF file containing Landsat satellite imagery of Los Angeles, CA after Janurary 2025
- io-lulc-annual-v02 accessed via MPC STAC Catalog

### References

1\. **Los Angeles Times:** Los Angeles Times. (2025, December 17). After the fires: L.A.'s double disaster left thousands of scars, and the healing will take years. <https://www.latimes.com/after-the-fires>

2\. **PBS News:** Associated Press. (2026, January 7). A year after the LA wildfire disaster, key numbers show how it unfolded and the toll left behind. PBS News. <https://www.pbs.org/newshour/nation/a-year-after-the-la-wildfire-disaster-key-numbers-show-how-it-unfolded-and-the-toll-left-behind>

3\. **NASA Earth Observatory:** Riebeek, H. (2014, March 14). Why is that forest red and that cloud blue? How to interpret a false-color satellite image. NASA Earth Observatory. <https://science.nasa.gov/earth/earth-observatory/how-to-interpret-a-false-color-satellite-image/>

4\. **State of California:** State of California. (2025, August 14). Track LA's progress: 2025 Los Angeles fires. CA.gov. Retrieved December 11, 2026, from <https://www.ca.gov/lafires/track-progress/>