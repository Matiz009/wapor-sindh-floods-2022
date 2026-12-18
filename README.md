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

## Validation: how good is WaPOR rainfall here?
WaPOR v3 precipitation is derived from CHIRPS, so I checked it against an **independent** satellite product, NASA GPM IMERG Final V07, and against the one public gauge total for the event, Padidan (PMD), 1–25 August 2022.

| Test | Result |
|---|---|
| Monthly AOI mean 2022, WaPOR vs IMERG | r = 0.93, bias −29 %, RMSE 76 mm |
| Jul–Sep total (AOI mean) | WaPOR 664 mm vs IMERG 902 mm (−26 %) |
| July / August | July +10 % (342 vs 312 mm); August −45 % (315 vs 574 mm) |
| Jul–Sep pixel by pixel (0.1°, n = 750) | r = 0.32, bias −26 % |
| Padidan gauge, 1–25 Aug (1,187 mm) | WaPOR 386 mm (33 %), IMERG 666 mm (56 %) |

**What it means**
- WaPOR gets the **timing** of the 2022 monsoon right (r = 0.93), but it **under-estimates the amount**, mainly in August, the peak month.
- Its **spatial pattern** agrees only weakly with IMERG (pixel r = 0.32). IMERG puts the heaviest Jul–Sep rain further west, around Larkana–Qambar Shahdadkot–Dadu, where WaPOR is 30–60 % lower.
- Both satellites fall well short of the Padidan gauge, as expected for point extremes in convective storms; WaPOR falls shorter.
- The 301 % anomaly compares WaPOR with its own long-term mean, so a steady bias cancels out. Because WaPOR's shortfall is concentrated in the extreme month, the 2022 anomaly is more likely **understated than overstated**. The location of the anomaly peak should be read with caution.

**Limitations:** one region, one year, one gauge. IMERG is a reference, not the truth, and IMERG Final is itself adjusted to GPCC gauge data monthly. The CHIRPS lineage check was skipped: the Climate Hazards Center returned HTTP 404 for the 2022 files, and NOAA's ERDDAP copy does not cover August 2022.

Files: `validation/validate_wapor_rainfall.ipynb` (runs free in Colab with a NASA Earthdata account), `validation/validation_run.html` (executed run), `validation/validation_summary.json`, `validation/fig_v1_monthly_padidan.png`, `validation/fig_v2_spatial.png`.

## Files
- `index.html`: project page
- `notebook.html`: the executed notebook, with outputs and the animation
- `6_Final_Assignment_WaPOR_PCP_Sindh2022.ipynb`: the notebook (run it with the `python38` kernel on the Geoversity hub)
- `assets/Final_Assignment_Report_Sindh_2022_WaPOR.pdf`: the one-page report
- `assets/summary_figure.png`: the result figure

Data: FAO WaPOR v3, GISMGR 2.0 API; NASA/JAXA GPM IMERG Final V07 (GES DISC); Padidan gauge total as reported by Copernicus EMS / GloFAS.
