# Analysis of Cold Season Precipitation Throughout Iowa

## Project Description
This project aims to analyze the changes in cold season precipitation types throughout Iowa an the surrounding areas from 2006-2025. The cold season was divided into 2 periods, early winter (November 1 through Jan. 15) and late winter (Jan 16 - March 31). 

Python was used to process hourly ASOS observations for weather codes. ArcGIS was than used to perform inverse distance weighting (IDW) to visualize spatial patterns in rain and snow. 
The goal was to determine if changes in precipitation types are consistent in Iowa and how these changes differ depending on the time in the season. 

## Data Sources
Hourly observations were obtained from Automated Surface Observing Systems (ASOS) stations through the Iowa Environmental Mesonet(IEM). Previously cleaned and organized data from my senior thesis project was than used. Station coordinates were also obtained from the IEM. 
Due to the size of the hourly station datasets, the cleaned station data are provided through CyBox rather than GitHub.

CyBox Link: https://iastate.box.com/s/t0ype9cj6d2lnrw8asnvyd18r65uxkka

Download the station data and place the 22 CSV files in a folder named `station_data` within the main project folder before running the Python scripts.

## Required Software and Python Modules
Software- Python 3.9.16, ArcGIS Pro, Spatial Analyst extension for ArcGIS Pro
Python Modules- os, csv, datetime, numpy, scipy, urllib.request, json, arcpy

## Project Files
cs_precip_script.py: Reads hourly station data, classifies precipitation types, and calculates precipitation hours, percentages, and differences between early and late winter.

precip_trends.py: Calculates precipitation trends per decade using linear regression and determines statistical significance using Kendall's tau.

cs_GIS_script.py: Downloads station coordinates from the IEM, combines coordinates with precipitation trends, creates point features, projects the data, and performs IDW interpolation.

cs_precip.atbx: ArcGIS Pro toolbox used to run the script tool.

station_data: Folder containing the cleaned hourly precipitation data for the 22 stations included in the analysis.

The following settings are defined within the scripts:

- Study period: 2006–2025
- Early winter: November 1–January 15
- Late winter: January 16–March 31
- Precipitation types: Rain, snow, frozen, and mixed
- Statistical significance threshold: 0.05
- Geographic coordinate system: WGS 1984 (EPSG:4326)
- Projected coordinate system: NAD83 / UTM Zone 15N (EPSG:26915)
- IDW cell size: 5000 meters
- IDW power: 1

The hourly station CSV files must contain the following fields: Date, SeasonYear, Precip, and WeatherCode.

## Instructions and Run Order
Run order: 
Step 1: Run cs_precip_script.py
This script reads the hourly station data, classifies precipitation types, and calculates precipitation hours, percentages, and differences between early and late winter.
Output files: Station_Precip_Results.csv and Station_Seasonal_Results.csv
Step 2: Run precip_trends.py
This script uses Station_Seasonal_Results.csv to calculate precipitation trends per decade and determine statistical significance.
Output file: Station_Precip_Trends.csv
Step 3: Run cs_GIS_script.py
This script downloads station coordinates from the Iowa Environmental Mesonet and combines them with the precipitation trends. It creates a geodatabase, generates point feature classes, projects the data, and performs IDW interpolation. This script must be run using the ArcGIS Pro Python environment. The Spatial Analyst extension are required to complete all operations.

Output files: Station_Trends_Coordinates.csv and Precipitation.gdb

Step 4: View and Develop Maps in ArcGIS Pro

Add the generated feature classes and rasters from Precipitation.gdb to a map in ArcGIS Pro. Additional selections, interpolation, symbology adjustments, and map layouts can be completed manually in ArcGIS Pro.

## Data Access
The hourly precipitation data used in this project were originally obtained from the Iowa Environmental Mesonet (IEM).
IEM ASOS Data: https://mesonet.agron.iastate.edu/request/download.phtml
The cleaned hourly station data used in this project are provided in the 'station_data' folder. These files were previously cleaned as part of my senior thesis research.
Station latitude and longitude coordinates are automatically downloaded from the IEM when running `cs_GIS_script.py`

CyBox Link: https://iastate.box.com/s/t0ype9cj6d2lnrw8asnvyd18r65uxkka
Download the station data and place the 22 CSV files in a folder named `station_data` within the main project folder before running the Python scripts.

## AI Disclosure
I used AI to trouble shoot some errors as I wrote my scripts. This helped me figure out what needed to be added to stuff we learned in classs. I used it to help download the coordinates from the IEM, and than also how convert my MATLAB files into CSVs to use. I did also ask what my options for plotting the data on a map were to try to get the best result. I did also have do a statistical test, which I used AI to look up how to do that on python.

An example of the prompt I used was "What is the best way to download coordiantes from a website for Python?" and followed by "Is there a specific way to do this through the IEM?"

Response: it provided guidance on downloading data from a website using Python. This approach was incorporated into the GIS script to download station coordinates from the Iowa Environmental Mesonet. The code was adapted to use the required ASOS networks and match the coordinates to the stations included in this project.
  
