## Summary of changes

- The southern boundary of RGI region 12 (Caucasus and Middle East) has been shifted south by 2° (from 32°N to 30°N) to encompass a cluster of glaciers which were previously unassigned.
- The region boxes for Alaska used to encompass some Islands in the Eastern hemisphere in the Bering Sea south of Russia and East of Kamtchatka. This box contains no glaciers (probably not for a long time) and it is now removed. 
- The data type of the old `rgi_code` attribute in the O1 region file is now `str` (was `int`). The `rgi_code` now has a leading zero, for example `02` instead of `2`. 
- Region 19 has been renamed to "*Subantarctic and Antarctic Islands*" (was: "*Antarctic and Subantarctic*")
- The polygon of RGI region 19 has been updated to remove antarctic mainland. Potentially, a new RGI region (`20`, "*Antarctic Mainland*") might be used in the future if glaciers are inventoried there.
- All abbreviations in the RGI subregion names have been replaced by their full name (e.g. "East Central" instead of "EC")
- The regions and subregion files now have a field called `long_code` which contains a string representing the full region name, but in lowercase and with underscores (e.g. `02_western_canada_usa`). This field will be used to name the RGI shapefiles.
- The subregion `05-11` `Greenland Ice Sheet` has been removed. It serves no purpose.
- The `WGMS_CODE` column has been deleted from all files.
- `RGI_CODE` is now called like in the RGI7 files: `o1region`, `o2region`
- all columns are lower case

## Known issues in RGI7 region files

- Greenland (RGI05) currently has no subregions. This should be discussed for RGI v7.1
- Some region boundaries are running *through* glacier outlines. If at all possible, it would be preferable for region boundaries to pass through valley floors in order to avoid ambiguities. There is currently no agenda regarding this change.

## Links

- region files: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/00_rgi70_regions
- executed notebook: https://nbviewer.jupyter.org/urls/cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_scripts/workflow/preprocessing/01_rgi7_reg_files.ipynb?flush_cache=true

## Reviewed by

- 