# Bagmati River corridor: land cover change, 2015–2024

Land cover mapping and change analysis for the Bagmati River watershed in Nepal (about 3,750 km², from Kathmandu to Rautahat), using Landsat imagery in Google Earth Engine.

## Results

Areas are from the 2015–2024 transition matrix, which counts only pixels that are cloud-free in both years.

| Class | 2015 (km²) | 2024 (km²) | Net change (km²) |
|---|---:|---:|---:|
| Dense vegetation | 2,148.8 | 2,199.6 | +50.8 |
| Sparse or degraded vegetation | 989.6 | 928.4 | −61.2 |
| Built-up or bare soil | 244.9 | 262.8 | +17.9 |
| Water | 96.2 | 88.7 | −7.5 |

The largest transitions between classes:

- Sparse to dense vegetation: 117.8 km²
- Sparse vegetation to built-up or bare soil: 70.3 km²
- Dense to sparse vegetation: 69.6 km²

Overall accuracy on held-out samples is 83.7 % for 2015 (kappa 0.782) and 83.9 % for 2024 (kappa 0.786). The reference labels come from ESA WorldCover 2021, so this measures agreement with WorldCover, not with field data.

## Method

1. **Imagery.** Cloud-masked dry-season median composites: Landsat 8 (November 2015 to February 2016) and Landsat 9 (November 2024 to February 2025), Collection 2 surface reflectance, 30 m.
2. **Predictors.** Spectral bands, NDBI, MNDWI and NDVI (NDVI for 2015 only), with elevation, slope and aspect from the Copernicus DEM.
3. **Training samples.** Stratified random points from ESA WorldCover 2021, grouped into four classes. The 2015 points are limited to pixels where NDVI changed by less than 0.10 between the two dates.
4. **Classification.** A separate Random Forest (100 trees) for each year, with a 70/30 split between training and test samples.
5. **Water.** A 2024 monsoon-season MNDWI mask assigns the seasonally dry riverbed to water in both maps.

## Maps

![Land cover in 2015 and 2024](LULC%20Bagmati.png)

![NDVI in 2015 and 2024](NDVI%20Bagmati.png)

## Files

| File | Content |
|---|---|
| `bagmati_lulc.js` | Earth Engine script: composites, classification, accuracy, change detection and exports |
| `Sankeydiagram.py` | Interactive Sankey diagram of the transitions (Plotly) |
| `*.png` | Maps and summary graphic |

## How to run

1. Paste `bagmati_lulc.js` into the [Earth Engine Code Editor](https://code.earthengine.google.com/). Import the basin boundary as `watershed` and a Copernicus DEM image as `dem`, then run it.
2. For the diagram, run `pip install plotly` and then `python Sankeydiagram.py`.

## Data

Landsat Collection 2 (USGS), ESA WorldCover v200 (2021) and Copernicus DEM (30 m).

## Author

Mission Bhattarai
