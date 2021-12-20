**This wiki summarizes the RGI7 outline selection workflow for each RGI region**

You will find a detailed description of each region and links to the files / script on the table of contents on the right of this page.

![image](https://user-images.githubusercontent.com/10050469/146846864-5481d633-e7ca-4fdb-b0d5-ff5708142a8b.png)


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
