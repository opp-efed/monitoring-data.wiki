## Overview

The precipitation estimation tool (opp-efed/monitoring-data/precip) overlays the watersheds corresponding to a series of points with precipitation data, and applies a "time-of-travel" routine at a daily timestep to simulate the dispersal of precipitation through the watershed.

## Requirements

* Python 3
* Numpy and Pandas packages for Python
* ArcGIS 10 or higher

## Input Data

* **Watershed Navigators** - P:\GIS_Data\opp-efed\national-data\HydroFiles
* **Weather Files** - P:\GIS_Data\opp-efed\WeatherFiles
* **Weather Grid** - P:\GIS_Data\opp-efed\national-data\WeatherFileGrid
* **NHD Plus** - P:\GIS_Data\NHDPlus2\NHDPlusV2

## Walkthrough

1. Get all required input datasets (weather files, weather file grid, NHD Plus) and make sure paths in paths.py
point to these files. These datasets can be found at P:\GIS_Data\opp-efed\monitoring-data

2. Create a shapefile from your lat/longs

3. Adjust the 'run id' (can be anything you want) and input shapefile parameters in paths.py

4. Run 0_overlay_points.py. This will overlay the sample sites onto NHD Plus catchments and regions

5. Run 1_get_watersheds.py using the point/NHD pairs generated in step 1. This identifies all upstream
reaches for each sampling point.

6. Run 2_watershed_grid.py. This identifies the weather grid cells that overlap the watersheds for each
intake location, and the proportion of grid cells that overlap the edges.

7. Run 3_pull_time_series.py.  This will add up all the precipitation time series for each watershed
and apply time of travel offsets