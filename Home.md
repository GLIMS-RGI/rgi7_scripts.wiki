**This wiki summarizes the RGI7 outline selection workflow for each RGI region**

You will find a detailed description of each region and links to the files / script on the table of contents on the right of this page.

**Important!** These data and numbers are **preliminary**, they **WILL** change during the review process. 

---

Note: all regions are more or less complete (with the occasional small issue here and there), except for:
- RGI04: a region wide inventory is currently being finalized by Frank Paul and colleagues, and will be submitted in January
- RGI17: the national inventories selected by the community are not compatible at the Chile / Argentina border. As is, we can't use them for RGI7. If you have time to work on this problem, please let us know!

---

![image](https://user-images.githubusercontent.com/10050469/146846864-5481d633-e7ca-4fdb-b0d5-ff5708142a8b.png)

| O1Region   |   Area RGI6 |   Area RGI7a |   Diff A (%) |   N RGI6 |   N RGI7a |   Diff N (%) |
|:-----------|------------:|-------------:|-------------:|---------:|----------:|-------------:|
| 01         |       86725 |        86723 |          0   |    27108 |     27106 |          0   |
| 02         |       14524 |        14530 |          0   |    18855 |     18859 |          0   |
| 03         |      105110 |       105344 |          0.2 |     4556 |      5207 |         14.3 |
| 04         |       40888 |        40888 |          0   |     7415 |      7415 |          0   |
| 05         |      130071 |       131286 |          0.9 |    20261 |     20843 |          2.9 |
| 06         |       11059 |        11059 |          0   |      568 |       567 |         -0.2 |
| 07         |       33958 |        33958 |          0   |     1615 |      1667 |          3.2 |
| 08         |        2949 |         2961 |          0.4 |     3417 |      3506 |          2.6 |
| 09         |       51591 |        51591 |          0   |     1069 |      1069 |          0   |
| 10         |        2410 |         2638 |          9.5 |     5151 |      7113 |         38.1 |
| 11         |        2092 |         2124 |          1.5 |     3927 |      4087 |          4.1 |
| 12         |        1306 |         1432 |          9.6 |     1888 |      2431 |         28.8 |
| 13         |       49303 |        50344 |          2.1 |    54429 |     75420 |         38.6 |
| 14         |       33568 |        33075 |         -1.5 |    27988 |     37426 |         33.7 |
| 15         |       14734 |        16044 |          8.9 |    13119 |     18542 |         41.3 |
| 16         |        2341 |         1951 |        -16.7 |     2939 |      3829 |         30.3 |
| 17         |       29429 |        29436 |          0   |    15908 |     15909 |          0   |
| 18         |        1161 |          886 |        -23.7 |     3537 |      3018 |        -14.7 |
| 19         |      132867 |       132870 |          0   |     2752 |      2752 |          0   |
| Global     |      746092 |       749148 |          0.4 |   216502 |    256766 |         18.6 |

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
