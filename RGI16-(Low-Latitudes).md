## Outlines

- Updates in Peru, Bolivia, Argentina, Chile. 
- same as RGI6 in Ecuador, Columbia, Mexico, E Africa, New Guina. 

For the new inventories in Argentina and Chile, **we removed the rock glaciers from the sample** (several hundreds).

![image](https://user-images.githubusercontent.com/10050469/146656833-d4bca549-a4b0-494a-9d43-672f8973d6b2.png)

![image](https://user-images.githubusercontent.com/10050469/146656847-915bf8cc-d6e0-4e21-85cd-5b54b4a6a1e7.png)
| subm_id       | 591                                                                    | 748                     | 730                                                                 | 700                                                                                   |
|:--------------|:-----------------------------------------------------------------------|:------------------------|:--------------------------------------------------------------------|:--------------------------------------------------------------------------------------|
| N             | 2931                                                                   | 3586                    | 71                                                                  | 21                                                                                    |
| A             | 2344.0                                                                 | 1747.0                  | 13.2                                                                | 1.5                                                                                   |
| analysts      | Kienholz, Miles, Sharp, Wyatt                                          | Goerlich, Paul, Rastner | Albornoz, Arias, Barcaza, Garcia, Nussbaumer, Tapia, Valdes, Videla | Castro, Gargantini, Gimenez, Hidalgo, Masiokas, Pecker Marcosig, Pitte, Ruiz, Zalazar |
| submitters    | Cogley                                                                 | Paul                    | Barcaza                                                             | Hidalgo                                                                               |
| release_date  | 2015                                                                   | 2021                    | 2018                                                                | 2018                                                                                  |
| geog_area     | Randolph Glacier Inventory; Umbrella RC for merging the RGI into GLIMS | Various (GlobGlacier)   | Chilean glaciers, between -18 and -56 degrees latitude              | Argentina                                                                             |
| src_date_mode | 2000                                                                   | 1998                    | 2002                                                                | 2009                                                                                  |
| src_date_min  | 1990                                                                   | 1998                    | 2002                                                                | 2008                                                                                  |
| src_date_max  | 2009                                                                   | 1998                    | 2002                                                                | 2010                                                                                  |

![image](https://user-images.githubusercontent.com/10050469/146656841-407cb02d-b012-4bce-ab21-c3c86f4513e7.png)

## Known issues in 7a

- [ ] Mount Kibo outline in GLIMS has artefacts: https://github.com/GLIMS-RGI/rgi7_scripts/issues/31 
- [ ] Cotopaxi outline in GLIMS is outdated: https://github.com/GLIMS-RGI/rgi7_scripts/issues/30
- [ ] We may have missed a few Columbian glaciers are the Chile / Columbia border. I preferred to stick to the Chilean inventory to avoid weird inconsistencies.
- [ ] The Chilean inventory is missing the glacier classification attribute in GLIMS: https://github.com/GLIMS-RGI/rgi7_scripts/issues/32
- [ ] In general this region is quite challenging. It needs a thorough review.

## Links

- data: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_tar/RGI16.tar.gz
- all GLIMS inventories: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l0_tmp_data/rgi16_inventories.tar.gz
- selected GLIMS inventories without rock glaciers: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l0_tmp_data/rgi16_sel_inventories.tar.gz
- executed notebook: https://nbviewer.jupyter.org/urls/cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_scripts/workflow/RGI16.ipynb?flush_cache=true
