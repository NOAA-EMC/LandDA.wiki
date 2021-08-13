## Evaluation capabilities:
### 1. Python scripts
### 2. METplus verification package
### 3. Vsbd verification 
## Python scripts evaluations:
* ### Synthetic Snow depth evaluation experiment 
* Comparing true model run (with observed atmospheric forcing) with OI data assimilation output ([Flowchart](https://drive.google.com/drive/folders/1DoKT56QR2bODJpb8mlzxKdugzXFx1ZtY?usp=sharing)), checking:
1. Water budget plots [Examples](https://drive.google.com/drive/folders/1MyxPloQFTwb4g8YZQF1D0hZ6JR8A6bY6?usp=sharing)
2. Energy budget plots [Examples](https://drive.google.com/drive/folders/1XPr7-Dt-5fQRbAAwC8fwGhxzYiYaDU-5?usp=sharing)
3. O-F
## METplus verification package capabilities:
This package ([EMC_verif-global](https://github.com/NOAA-EMC/EMC_verif-global.git)) has been designed to initially recreated all the verification capabilities that were present within the VSDB Global Verification Package (Grid-to-Grid Verification, Grid-to-Observations Verification, Precipitation Verification, Satellite Verification, Tropical Cyclone Verification, 2D Lat-Lon Maps Verification, Data Assimilation Verification). 
* ### Reformat Tools create: 
1. Point NetCDF  and Gridded NetCDF obs data from ASCII point, BUFR point, MADIS point, HDF LIDAR, IODA point data.
2. Gridded NetCDF data from MODIS and WWMCA obs data
3. Gidded NetCDF data from Gridded Fcst and Anly data
4. DLand NetCDF data from ASCII land data
* ### Statistic Tools:
1. **GridDiag**: Creates histograms (probability distributions when normalized) for an arbitrary collection of data fields and levels.
2. **EnsembleStat**: Provide useful statistical information on the relationship between observation data (in both grid and point formats) to an ensemble forecast. 
3. **PointStat**: Provides the infrastructure to read in gridded model data and netCDF point observation data to perform grid-to-point (grid-to-obs) verification.
* ### Analysis Tools:
**Stat-Analysis** : Can tie together results from other MET tools (including PointStat, GridStat, EnsembleStat, and WaveletStat) and provide summary statistical information.
* ### Plot Tools:
1. **Plot data plane**
2. **Plot point obs**
3. **Plot MODE field**
## Vsbd verification package capabilities:
* Generates forecast performance stats in VSDB format 
* Makes a variety of graphics to compare anomaly correlation and RMSE among different experiments.
* Makes graphics of CONUS precip skill scores, and fits to rawindsonde and surface observations, forecast maps and analysis increments maps.
## Outstanding Issues
