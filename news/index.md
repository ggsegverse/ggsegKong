# Changelog

## ggsegKong 2.0.2

- `kong2022_900` draws `rh_17networks_RH_DefaultA_FPole_1` again: the
  rebuilt pipeline grows a parcel no 2D camera can see over its
  neighbours for the projection, so the label set is complete at 900

## ggsegKong 2.0.1

- The package describes itself as part of the ggsegverse

## ggsegKong 2.0.0

- `kong2019` and all `kong2022_*` parcellations are rebuilt with the
  current ggseg.extra pipeline as S7 `ggseg_atlas` objects. The label
  sets are unchanged except `kong2022_900`, which drops the phantom row
  `rh_17networks_RH_DefaultA_FPole_1` that was listed but never drawn;
  `region` now follows the label/region/display contract and `display`
  keeps the source spelling. `kong2019` is now polished (simplified and
  smoothed) like the `kong2022_*` objects, which makes the package
  smaller. Requires ggseg.formats \>= 0.0.4.9073.

## ggsegKong 1.0.2

- Atlas 2D geometry migrated to the sf-optional `brain_polygons` format
  (`ggseg.formats` 0.0.3). The atlases now render without `sf` and its
  GDAL/GEOS/PROJ system libraries, enabling wasm and air-gapped
  installs. Plots are unchanged.
