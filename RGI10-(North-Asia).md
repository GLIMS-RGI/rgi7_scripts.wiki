## Outlines

Several updates to RGI6. 

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI10/isrgi6_map.png)

| subm_id       | 636                                                                    | 698    | 726        | 743                           |
|:--------------|:-----------------------------------------------------------------------|:-------|:-----------|:------------------------------|
| N             | 1646                                                                   | 2984   | 12         | 2471                          |
| A             | 394.0                                                                  | 1245.2 | 73.0       | 926.7                         |
| analysts      | Cogley, Earl, Gardner, Raup                                            | Sakai  | Kochtitzky | Barr, Khromova, Paul, Rastner |
| submitters    | Cogley                                                                 | Sakai  | Kochtitzky | Paul                          |
| release_date  | 2015                                                                   | 2018   | 2021       | 2021                          |
| geog_area     | Randolph Glacier Inventory; Umbrella RC for merging the RGI into GLIMS | Asia   | Canada     | Various (GlobGlacier)         |
| src_date_mode | 2013                                                                   | 2002   | 1999       | 2000                          |
| src_date_min  | 1999                                                                   | 1996   | 1999       | 2000                          |
| src_date_max  | 2013                                                                   | 2008   | 2000       | 2016                          |


- 636 is RGI6
- 698 is GAMDAMv2 - we use it
- 726 is a mapping of a few remaining nominal glaciers on three De Long Islands
- 743 is an update of the Barr inventory for Kamchatka

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI10/inventory_map.png)

We also removed nominal glaciers on Wrangel Island - there does not seem to be glaciers there.

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI10/date_hist.png)

## Known issues in 7a

- possibly some small glaciers in the Sayan Mountains may not have been mapped in GAMDAM v2, but its hard to tell. 
- similarly, southern Kamchatka has a few outlines which are not in 743
- [ ] GAMDAM v2 needs to be ingest in GLIMS again: https://github.com/GLIMS-RGI/rgi7_scripts/issues/3

## Links

- data: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_tar/RGI10.tar.gz
- all GLIMS inventories: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l0_tmp_data/rgi10_inventories.tar.gz
- executed notebook: https://nbviewer.jupyter.org/urls/cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_scripts/workflow/RGI10.ipynb?flush_cache=true

## Reviewed by

- 