The CURE Local Scale Surface Temperature Dynamics Application (AP01) is developing time series of maps of urban surface temperature of 100 m x 100 m spatial resolution (local scale). This refers to the skin temperature that is the temperature of the surface elements (°C) at the time of the satellite acquisition and should not be confused with the air temperature near the ground.

## Table of Contents
- [APP01 Local scale surface temperature dynamics](#APP01-Local-scale-surface-temperature-dynamics)
  * [Cities of Implementation](#Cities-of-Implementation)
  * [User Parameters](#User-Parameters)
  * [Input Data](#Input-Data)
  * [Output Data](#Output-Data)


## Cities of Implementation
| Front-runner  | Follower |
| :-----------: | :------: |
| Berlin        | Bristol  |
| Copenhagen    | Ostrava  |
| Heraklion     | Basel    |
|               | Munich   |
|               | San Sebastian |
|               | Vitoria-Gasteiz|


## User Parameters
1. **Area of Interest** (Select between available cities, predefined area to cover the whole city)
2. **Date Range** (between 2018 and 2019)

## Input Data

| Data Source             | Product |
| :-----------:           | ------  |
| Local                   | Land Cover |
| C3S                     | [ERA5 hourly data on single levels from 1979 to present](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-single-levels?tab=form)  |
| Copernicus<br>Satellite | [Sentinel-2 Level-2A Bottom Of Atmosphere (BOA) reflectance images](https://sentinel.esa.int/web/sentinel/user-guides/sentinel-2-msi/product-types/level-2a) |
| Copernicus<br>Satellite | [Sentinel-3 SLSTR Level-1B Thermal imagery](https://sentinel.esa.int/web/sentinel/user-guides/sentinel-3-slstr/product-types/level-1b) |

## Output Data
The output maps will be made available as one **GeoTiff** (image files with geographic information) per Sentinel-3 acquisition at **100x100m** resolution.