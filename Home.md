**This wiki summarizes the RGI7 outline selection workflow for each RGI region**

You will find a detailed description of each region and links to the files / script on the table of contents on the right of this page.

**Important!** These data and numbers are **preliminary**, they **WILL** change during the review process. 

---

Note: all regions are nearly complete (with the occasional small issue here and there), **except for**:
- **RGI04**: a region wide inventory is currently being finalized by Frank Paul, Philipp Rastner and colleagues, and will be submitted in January
- **RGI17**: the national inventories selected by the community are not compatible at the Chile / Argentina border. Frank Paul and Philipp Rastner are working on this issue.

---

![image](https://cluster.klima.uni-bremen.de/~fmaussion/misc/rgi7_data/l3_rgi7a_plots/global_map.png?maxAge=2592000)

| O1Region   |   Area RGI6 |   Area RGI7a |   Diff A (%) |   N RGI6 |   N RGI7a |   Diff N (%) |
|:-----------|------------:|-------------:|-------------:|---------:|----------:|-------------:|
| 01         |       86725 |        86724 |          0   |    27108 |     27107 |          0   |
| 02         |       14524 |        14530 |          0   |    18855 |     18859 |          0   |
| 03         |      105110 |       105371 |          0.2 |     4556 |      5227 |         14.7 |
| 04         |       40888 |        40530 |         -0.9 |     7415 |     10934 |         47.5 |
| 05         |       89717 |        90370 |          0.7 |    19306 |     19888 |          3   |
| 06         |       11059 |        11059 |          0   |      568 |       568 |          0   |
| 07         |       33958 |        33958 |          0   |     1615 |      1667 |          3.2 |
| 08         |        2949 |         2949 |          0   |     3417 |      3413 |         -0.1 |
| 09         |       51591 |        51595 |          0   |     1069 |      1069 |          0   |
| 10         |        2410 |         2638 |          9.5 |     5151 |      7130 |         38.4 |
| 11         |        2092 |         2124 |          1.5 |     3927 |      4087 |          4.1 |
| 12         |        1306 |         1432 |          9.6 |     1888 |      2431 |         28.8 |
| 13         |       49303 |        50344 |          2.1 |    54429 |     75614 |         38.9 |
| 14         |       33568 |        33075 |         -1.5 |    27988 |     37563 |         34.2 |
| 15         |       14734 |        16044 |          8.9 |    13119 |     18588 |         41.7 |
| 16         |        2341 |         1928 |        -17.6 |     2939 |      3698 |         25.8 |
| 17         |       29429 |        27675 |         -6   |    15908 |     30700 |         93   |
| 18         |        1161 |          886 |        -23.7 |     3537 |      3018 |        -14.7 |
| 19         |      132867 |       132870 |          0   |     2752 |      2752 |          0   |
| Global     |      705738 |       706110 |          0.1 |   215547 |    274313 |         27.3 |

*Reminder: the numbers above are preliminary*

## RGI generation workflow

Each RGI region is created in one script (a Jupyter Notebook). All regions contain more or less the same steps, which can be briefly described as such:
1. **Read ALL outlines** out of GLIMS (see [preprocessing](https://github.com/GLIMS-RGI/rgi7_scripts#01-pre-processing-workflow) for more details about how we fetch GLIMS data). These outlines are already cropped to the region of interest.
2. We provide an **overview of the content**: this is a list of the different inventories  and submissions to GLIMS, with information about total area covered and who submitted and generated the outlines. Since this information is often not enough, what we do next is to store each inventory in a separate file for manual checks in qGIS.
3. **Outline selection.** Here we based our decisions based on recommendations from the community (for example, the consensus is that GAMDAM v2 is the best inventory for HMA) or, when these recommendations were not applicable (e.g. for RGI17), we fall back to reproducing RGI6. The outline selection in practice can be either trivial (one inventory per region or subregion, no overlap) or more complex (inventories overlap). In the latter case, we use additional region polygons (drawn in qGIS and stored as a shapefile) to help the process of a specific inventory for a subregion and then discard the others.
4. **Sanity checks and plots**: this is mostly to write the documentation in this wiki - the plots and tables are then copied in here.
5. **Quantitative quality checks**: we comparing the generated data to the reference inventores: e.g. RGI6 where the outlines did not change and, when possible, the original inventory that was submitted to GLIMS. This step is necessary because several things can go wrong either in the GLIMS ingest procedure, our in our preprocessing workflow. We can almost never guarantee a 1 to 1 equivalence to the original inventory, but we try. When we do not succeed, we [open an issue](https://github.com/GLIMS-RGI/rgi7_scripts/issues) about the problem.

## How to contribute

See [the review instructions](https://github.com/GLIMS-RGI/rgi7_scripts/wiki/Contribute-to-the-review-process-of-RGI7-alpha).
