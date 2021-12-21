## Outlines

- Updates in Peru, Bolivia, Argentina, Chile. 
- same as RGI6 in Ecuador, Columbia, Mexico, E Africa, New Guina. 

For the new inventories in Argentina and Chile, **we removed the rock glaciers from the sample** (several hundreds). Note that while the Argentina and Chile inventories are OK for this region, they cannot be used for RGI17 just below (see the RGI17 page for context).

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI16/isrgi6_map.png)

| subm_id       | 591                                                                    | 748                     | 730                                                                 | 700                                                                                   |
|:--------------|:-----------------------------------------------------------------------|:------------------------|:--------------------------------------------------------------------|:--------------------------------------------------------------------------------------|
| N             | 188                                                                    | 3549                    | 71                                                                  | 21                                                                                    |
| A             | 199.1                                                                  | 1737.2                  | 13.2                                                                | 1.5                                                                                   |
| analysts      | Kienholz, Miles, Sharp, Wyatt                                          | Goerlich, Paul, Rastner | Albornoz, Arias, Barcaza, Garcia, Nussbaumer, Tapia, Valdes, Videla | Castro, Gargantini, Gimenez, Hidalgo, Masiokas, Pecker Marcosig, Pitte, Ruiz, Zalazar |
| submitters    | Cogley                                                                 | Paul                    | Barcaza                                                             | Hidalgo                                                                               |
| release_date  | 2015                                                                   | 2021                    | 2018                                                                | 2018                                                                                  |
| geog_area     | Randolph Glacier Inventory; Umbrella RC for merging the RGI into GLIMS | Various (GlobGlacier)   | Chilean glaciers, between -18 and -56 degrees latitude              | Argentina                                                                             |
| src_date_mode | 2000                                                                   | 1998                    | 2002                                                                | 2009                                                                                  |
| src_date_min  | 1990                                                                   | 1998                    | 2002                                                                | 2008                                                                                  |
| src_date_max  | 2002                                                                   | 1998                    | 2002                                                                | 2010                                                                                  |

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI16/inventory_map.png)

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI16/date_hist.png)

## Known issues in 7a

- [ ] Mount Kibo outline in GLIMS has artifacts: https://github.com/GLIMS-RGI/rgi7_scripts/issues/31 
- [ ] Cotopaxi outline in GLIMS is outdated: https://github.com/GLIMS-RGI/rgi7_scripts/issues/30
- [ ] We may have missed a few Columbian glaciers are the Chile / Columbia border. I preferred to stick to the Chilean inventory to avoid weird inconsistencies.
- [ ] The Chilean inventory is missing the glacier classification attribute in GLIMS: https://github.com/GLIMS-RGI/rgi7_scripts/issues/32
- [ ] In general this region is quite challenging. It needs a thorough review.

## Links

- data: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_tar/RGI16.tar.gz
- all GLIMS inventories: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l0_tmp_data/rgi16_inventories.tar.gz
- selected GLIMS inventories without rock glaciers: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l0_tmp_data/rgi16_sel_inventories.tar.gz
- executed notebook: https://nbviewer.jupyter.org/urls/cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_scripts/workflow/RGI16.ipynb?flush_cache=true

## Reviewed by

- 
