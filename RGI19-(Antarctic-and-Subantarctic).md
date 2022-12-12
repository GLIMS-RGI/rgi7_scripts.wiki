## Outlines

Substantial changes to RGI6, to correct for [georeferencing issues](https://github.com/GLIMS-RGI/rgi7_scripts/issues/61)

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI19/isrgi6_map.png?maxAge=2592001)

| subm_id       | 585                                                                    | 700                                                                                   | 769                                            | 798                                            | 805                                            | 806                                            | 807                                            |
|:--------------|:-----------------------------------------------------------------------|:--------------------------------------------------------------------------------------|:-----------------------------------------------|:-----------------------------------------------|:-----------------------------------------------|:-----------------------------------------------|:-----------------------------------------------|
| N             | 1966                                                                   | 31                                                                                    | 340                                            | 7                                              | 69                                             | 23                                             | 214                                            |
| A             | 117731.4                                                               | 242.8                                                                                 | 536.8                                          | 2684.6                                         | 6529.7                                         | 2985.6                                         | 1675.4                                         |
| analysts      | Berthier, Bliss, Cogley, LeBris, Paul                                  | Castro, Gargantini, Gimenez, Hidalgo, Masiokas, Pecker Marcosig, Pitte, Ruiz, Zalazar | Mabileau, Paul, Rastner                        | Berthier, Lebreton                             | McNabb                                         | McNabb                                         | Cha, Gould, Kochtitzky, Merrill                |
| submitters    | Bliss                                                                  | Hidalgo                                                                               | Paul                                           | Berthier                                       | McNabb                                         | McNabb                                         | Kochtitzky                                     |
| release_date  | 2015                                                                   | 2018                                                                                  | 2022                                           | 2022                                           | 2022                                           | 2022                                           | 2022                                           |
| geog_area     | Randolph Glacier Inventory; Umbrella RC for merging the RGI into GLIMS | Argentina                                                                             | Kerguelen Island and other Antarctic Periphery | Kerguelen Island and other Antarctic Periphery | Kerguelen Island and other Antarctic Periphery | Kerguelen Island and other Antarctic Periphery | Kerguelen Island and other Antarctic Periphery |
| src_date_mode | 2003                                                                   | 2011                                                                                  | 2001                                           | 2002                                           | 2000                                           | 2000                                           | 2020                                           |
| src_date_min  | 1956                                                                   | 2004                                                                                  | 2001                                           | 2000                                           | 1999                                           | 2000                                           | 1997                                           |
| src_date_max  | 2005                                                                   | 2017                                                                                  | 2022                                           | 2002                                           | 2000                                           | 2002                                           | 2020                                           |


![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI19/inventory_map.png?maxAge=2592001)

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI19/date_hist.png?maxAge=2592001)

## Known issues in 7a

- [x] Some of the islands have very poor georeferencing: https://github.com/GLIMS-RGI/rgi7_scripts/issues/61
- [x] Small rock outcrops missing in GLIMS (3 km2 in total, no biggie)
- [ ] In general, several outlines in RGI19 still lack divides.

## Links

- data: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_tar/RGI19.tar.gz
- all GLIMS inventories: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l0_tmp_data/rgi19_inventories.tar.gz
- executed notebook: https://nbviewer.jupyter.org/urls/cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_scripts/workflow/RGI19.ipynb?flush_cache=true

## Reviewed by

- Berthier, Etienne