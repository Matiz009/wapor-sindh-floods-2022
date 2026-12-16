# Monsoon rainfall of the 2022 Sindh floods (WaPOR v3)

Geoversity final assignment by **Mati ul Rehman**.

WaPOR v3 monthly precipitation (`L1-PCP-M`, CHIRPS-based, about 5 km) for the Lower Indus plain of Sindh, Pakistan (67.0–69.5°E, 25.5–28.5°N) in 2022. The steps:

- extracted with GDAL `/vsicurl/` subsetting,
- stacked and reprojected to UTM 42N at 5 km with ILWISPy,
- compared with the long-term monthly mean (`L1-PCP-M-AVG-LT`).

## Key results
| | Value |
|---|---|
| Annual rainfall 2022 (AOI mean) | 697 mm (245 % of the 284 mm normal) |
| Jul–Sep 2022 | 664 mm (301 % of the 221 mm normal) |
| Wettest months | July 342 mm, August 315 mm |
| Highest monsoon anomaly | 431 % of normal (north-east: Larkana–Khairpur–Jacobabad) |

## Files
- `index.html`: project page
- `notebook.html`: the executed notebook, with outputs and the animation
- `6_Final_Assignment_WaPOR_PCP_Sindh2022.ipynb`: the notebook (run it with the `python38` kernel on the Geoversity hub)
- `assets/Final_Assignment_Report_Sindh_2022_WaPOR.pdf`: the one-page report
- `assets/summary_figure.png`: the result figure

Data: FAO WaPOR v3, GISMGR 2.0 API.
