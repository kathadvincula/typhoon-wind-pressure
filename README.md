# Decoding Storm's Fury: Predicting Wind Speed from Central Pressure

DS211 Linear and Nonlinear Models, Department of Data Science, USTP

Predicts a typhoon's maximum sustained wind from its central pressure drop
in the Philippine Area of Responsibility (PAR), using NOAA IBTrACS data
(RSMC Tokyo, 1990 onward).

## Files
- Advincula_DS211_Typhoon_Poster_Analysis_v4.Rmd: full analysis
- Advincula_DS211_Typhoon_Poster_Analysis_v4.pdf: knitted report
- LICENSE: MIT (code only)

## Data (not included)
The IBTrACS CSV is too large for this repository. Download the West Pacific
subset, version v04r01 (ibtracs.WP.list.v04r01.csv), from
https://www.ncei.noaa.gov/products/international-best-track-archive
and save it in the same folder as the .Rmd.

## How to reproduce
1. Download the CSV as described above and place it next to the .Rmd.
2. Open the .Rmd in RStudio and install the packages: knitr, rmarkdown
   (PDF output also needs LaTeX, for example tinytex).
3. Click Knit. The script creates the figs/ and tables/ folders itself.

## Citation
Gahtan, J., Knapp, K. R., Schreck, C. J., III, Diamond, H. J., Kossin, J. P.,
& Kruk, M. C. (2024). International Best Track Archive for Climate
Stewardship (IBTrACS) Project, Version 4r01. NOAA NCEI.
https://doi.org/10.25921/82ty-9e16
