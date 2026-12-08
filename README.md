# eocm-agb-model

Aboveground biomass (AGB) service of the ESA project *EO in support of Carbon Markets*
(EOCM): Random Forest model (ONNX), openEO process definition and auxiliary data for
the CDSE openEO Federation.

## Contents
- `openeo_udp/eocm_agb.json` – openEO process definition (parameters `spatial_extent`, `temporal_extent`)
- `openeo_udp/coverage_eocm_agb.geojson` – service coverage (Vichada study area, Colombia)
- `assets/` – logos for the APEx catalogue records

## Releases
- `v1.0.0` – model with 34 features (Sentinel-1, Sentinel-2, ALOS-2), ONNX + calibration table
- `v1.1.0-s1s2` – model with 28 features (Sentinel-1, Sentinel-2)
- `alos2-vichada-v3` – ALOS-2 features as single-band Cloud-Optimized GeoTIFFs + static STAC item (used by the service)
- `alos2-vichada-v1`, `alos2-vichada-v2` – earlier ALOS-2 versions (superseded by v3)
- `eocm-agb-example-v1` – example output and thumbnail

## License
Apache License 2.0 (see `LICENSE`).

Contains modified Copernicus Sentinel data and modified JAXA ALOS-2/PALSAR-2 data (JAXA EORC).
