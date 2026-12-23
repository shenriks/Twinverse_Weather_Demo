This repository contains data generated with openSURFEX 9.0, which Finnish Meteorological Institute has set up to create high-resolution forecasts for the city of Lappeenranta in the context of EU project TWINVERSE.

The data is updated every three hours, and is updated roughly at 02:50, 5:50, 8:50...

The model is run in an orthogonal grid in Lambert confornal conic projection. LATLON_Lappeenranta.nc contains the latitudes (LAT) and longitudes (LON) for each grid cell (the middle point of each cell). The grid cell dimensions are 60 m x 60 m. At the time of writing (Dec 22, 2026) the domain contains 600x300 grid cells centered at 61.0503° N, 28.1792° E.  

The json files are for the GitHub page set up by FMI. The NetCDF files contain the singular variables in similar format to that of the SURFEX model output, only difference is that the model produces one file cointaining all the parameters for each hour.

The temperature data file (latest_temperature_data.nc) and the snow depth data file (latest_snow_depth_data.nc) contain the raw output variables (T2M and DSN_T_ISBA, respectively) from the SURFEX model. The slipperiness data file (latest_slipperiness_data.nc) contains the parameter SLIPPERINESS that is derived from the SURFEX output (temperature, snow, water melt) and SURFEX input (rainfall, snowfall) based on the different extreme slipperiness cases discussed in the context of the TWINVERSE project:

- ice on ground + snowfall
- ice on ground + rainfall
- ice on ground + water forms on the ice due to melting
- Hard packed snow + temperature around 0
- Uneven slush + temperature around 0


Each of these is given index 2-6, while slipperiness (basically just ice on ground and nothing extra) is given index value 1. The script does give index value 0 for cases that do not contain any of these conditions and -1 for cases that are unclear, but at the testing phase we recommend that these two are combined to a case of "No data on slipperiness", as the model results are not yet verified in any way and it would be dangerous to give a clearence of slipperiness conditions without certainty.

Model change log:
- 23.12.2026 16.30: Changed  --rain-converter totalprec to --rain-converter none
- 23.12.2026 19.23: Added rainfall threshold to slipperiness index, now 0.1 mm is required for the index 3
- 23.12.2026 19.23: Forcing base is carried from previous cycle