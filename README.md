# final-code-
This is a collection of everything that was used to run my script for URP 4560
Automates a check of the Daily Erosion Project (DEP) against measured USGS streamflow for Iowa HUC12 watersheds.
Author: Soledad (Sunny) Osberg
Course/Project: URP 4560
Date: 12/15/2026

What this project does: DEP estimates daily runoff and soil erosion for HUC12 watersheds across the Midwest. This workflow tests DEP's accuracy at the HUC12 scale:
Matches USGS stream gauges to the HUC12 watershed each one sits in (arcpy Spatial Join)
Downloads USGS daily discharge and drainage area (NWIS web services)
Converts discharge (cfs) to runoff depth (mm/day) so it matches DEP units
Merges with DEP daily runoff by HUC12 and date, and flags rain-event days
Writes totals, accuracy statistics, a scatter plot, and a gauge-level table for mapping in ArcGIS Pro

How to Run: 
1) Run the make_gauges.py one time.	This creates the usgs_gauges point layer in your geodatabase
2) Then run the usgs_vs_dep_runoff.py	each time you add DEP dates. This runs the comparison and creates the output files

Arguments: 
make_gauges.py - WORKSPACE: Path to your file geodatabase (...\project.gdb). Must already exist.
usgs_vs_dep_runoff.py:
  WORKSPACE	- Path to the file geodatabase
  HUC12_FC -	HUC12 polygons (...\project.gdb\huc12_iowa)
  USGS_SITES_FC -	Gauge points from make_gauges.py (...\project.gdb\usgs_gauges)
  DEP_DIR -	Folder with the DEP downloads. Searched recursively for idepv2_*.csv; the date is read from each file name.
  OUT_DIR	- Folder for results (created if missing)
  START_DATE, END_DATE -	USGS date range. Default: the 365 days before the day you run it.
  RAIN_EVENT_MM	- DEP precipitation (mm) at or above which a day counts as a rain event. Default: 12.7 mm (0.5 in).

Output Files: 
merged_daily.csv - One row per gauge per date: USGS flow and runoff (mm), DEP precipitation and runoff (mm), drainage area, rain-event flag
event_totals.csv	- Total USGS and DEP runoff per HUC12 over the loaded dates, plus the DEP/USGS ratio
accuracy_stats.csv	- R², Nash-Sutcliffe efficiency, percent bias, RMSE per HUC12 (needs many dates to be meaningful)
dep_vs_usgs_scatter.png	- DEP vs. USGS runoff on rain-event days with a 1:1 line

Additional Files needed:
DEP daily files from the DEP map: set Unit Convention to Metric, Date Selection to Single, tick Iowa under Shapefile Download. Each download is one date and contains idepv2_YYYYMMDD.csv.
