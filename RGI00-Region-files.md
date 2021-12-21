## Summary of changes

- Region 12 (Caucasus and Middle East): there is a cluster of glaciers south of the extent of the region and subregion polygons in RGI6. We shifted the southern boundary by 2° (from 32°N to 30°N) to encompass them.
- the data type of the RGI_CODE attribute in the region file of version 6 is int. For consistency with the RGI files, we changed it to be `str` (format with leading zero, for example `02`).

## Known issues in RGI7 region files

- Greenland (RGI05) currently has no subregions. This should be discussed for RGI v7.1
- Some region boundaries are running *through* glacier outlines. If at all possible, it would be preferable for region boundaries to pass through valley floors in order to avoid ambiguities. There is currently no agenda regarding this change.

## Links

- region files: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/00_rgi70_regions
- executed notebook: https://nbviewer.jupyter.org/urls/cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_scripts/workflow/preprocessing/01_rgi7_reg_files.ipynb?flush_cache=true

## Reviewed by

- 