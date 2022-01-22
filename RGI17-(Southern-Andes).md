## Outlines

*Currently: same as RGI6.*

**But we expect a full replace by Philipp and Frank. Until they submit, RGI6 is reproduced.**

**No need for review yet!**

Note that the Argentina and Chile inventories are OK for this region (and we planned to use them), but there are two issues:
- the Chile inventory has some issues (https://github.com/GLIMS-RGI/rgi7_scripts/issues/32) and would need some quality check / geometry cleaning.
- the Argentina inventory is dated 10 year later than Chile, and there are large inconsistencies at the border. As is we can't use them, or we would have to make a complex mix of RGI6 / Chile / Argentina inventories.

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI17/isrgi6_map.png)

| subm_id       | 592                                                                    | 97                                                     | 98                                                     | 99                                                     | 100                                                    | 101                                                    |
|:--------------|:-----------------------------------------------------------------------|:-------------------------------------------------------|:-------------------------------------------------------|:-------------------------------------------------------|:-------------------------------------------------------|:-------------------------------------------------------|
| N             | 15800                                                                  | 15                                                     | 39                                                     | 19                                                     | 23                                                     | 13                                                     |
| A             | 25470.8                                                                | 182.7                                                  | 739.6                                                  | 1015.9                                                 | 862.0                                                  | 1165.2                                                 |
| analysts      | De Angelis, Miles, Moelg, Paul, Sharp, Wyatt                           | Rivera                                                 | Rivera                                                 | Rivera                                                 | Rivera                                                 | Rivera                                                 |
| submitters    | Cogley                                                                 | Bown                                                   | Bown                                                   | Bown                                                   | Bown                                                   | Bown                                                   |
| release_date  | 2015                                                                   | 2005                                                   | 2005                                                   | 2005                                                   | 2005                                                   | 2005                                                   |
| geog_area     | Randolph Glacier Inventory; Umbrella RC for merging the RGI into GLIMS | Chilean glaciers, between -18 and -56 degrees latitude | Chilean glaciers, between -18 and -56 degrees latitude | Chilean glaciers, between -18 and -56 degrees latitude | Chilean glaciers, between -18 and -56 degrees latitude | Chilean glaciers, between -18 and -56 degrees latitude |
| src_date_mode | 2000                                                                   | 2001                                                   | 2001                                                   | 2001                                                   | 2001                                                   | 2001                                                   |
| src_date_min  | 2000                                                                   | 2001                                                   | 2001                                                   | 2001                                                   | 2001                                                   | 2001                                                   |
| src_date_max  | 2000                                                                   | 2001                                                   | 2001                                                   | 2001                                                   | 2001                                                   | 2001                                                   |

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI17/inventory_map.png)

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/RGI17/date_hist.png)

## Known issues in 7a

- [ ] about 7 km2 difference with RGI6, which is due to small inconsistencies here and there.

## Links

- data: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_tar/RGI17.tar.gz
- all GLIMS inventories: https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l0_tmp_data/rgi17_inventories.tar.gz
- executed notebook: https://nbviewer.jupyter.org/urls/cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_scripts/workflow/RGI17.ipynb?flush_cache=true

## Reviewed by

- 