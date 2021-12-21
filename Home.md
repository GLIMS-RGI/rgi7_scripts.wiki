**This wiki summarizes the RGI7 outline selection workflow for each RGI region**

You will find a detailed description of each region and links to the files / script on the table of contents on the right of this page.

![image](https://user-images.githubusercontent.com/10050469/146846864-5481d633-e7ca-4fdb-b0d5-ff5708142a8b.png)

**Important!** These data and numbers are **preliminary**, they WILL change during the review process.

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

## Selection workflow

Each RGI region has one scrip (a jupyter notebook) which realizes the following steps:
1. read ALL candidate outlines out of GLIMS (see [preprocessing](https://github.com/GLIMS-RGI/rgi7_scripts#01-pre-processing-workflow))
2. summarize the content (number of different inventories / submissions to GLIMS)
3. select the inventories to use. This can be either trivial (one inventory per region or subregion) or more complex, where selected inventories are used only for a specific domain. In the later case, we may use external polygons (drawn in a GIS software and stored as a shapefile) to help this process.
4. do simple sanity checks and plot the data for documentation in this wiki
5. do more complete quality checks by comparing the generated data to the reference inventory (e.g. RGI6 where the outlines did not change and, when possible, the original inventory that was submitted to GLIMS). This is necessary because GLIMS ingest code had issues in the past and cannot guarantee a 1 to 1 equivalence to the original inventory.

## Contribute to the review process of RGI7 alpha

"RGI7 alpha" files contain the current "best choice" out of the GLIMS database for each RGI region. 
If reviewed positively, this files will enter the "beta" phase (attributes) and eventually become RGI version 7.

### Submit issues in the RGI7 alpha region files

If you found a problem in one of the alpha files or would like to make a suggestion of change, start a new discussion in: https://github.com/GLIMS-RGI/rgi7_scripts/issues. We will do our best to address it. If possible, please suggest a way to address the issue, for example by pointing to the GLIMS outlines we should use instead.

### Solve issues in the RGI7 alpha region files

The RGI7 alpha files are created via python scripts. You will find the scripts in the workflow folder. They are usually quite simple. Solving an issue in the RGI7 alpha files might entail the following steps:
- if the outlines to change / add / delete are already in GLIMS, suggest a change in the region scripts
- if the outlines are in GLIMS but are wrong / strange, it might hint at a problem at the preprocessing scripts, or in GLIMS itself.
- if outlines need to be replaced or changed and are *not* in GLIMS, please discuss this with us first. Since all RGI outlines need to be fed to GLIMS before being available for the RGI, we have to consider time constraints as well
