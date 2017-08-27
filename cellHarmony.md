## Supervised Cell-State Classification analysis with cellHarmony ##

### Introduction ###

CellHarmony is a cell-matching algorithm to identify a cell's most similar analogue in a distinct single-cell RNA-Seq (scRNA-Seq) dataset. CellHarmony compares the expression profile of a given cell/sample in a query dataset to that in a reference [ICGS](ICGS) dataset, based on the relative euclidean distance of a query cell profile to all reference cells. CellHarmony uses [ICGS](ICGS) derived genes and cells as a reference for deriving lineage predictions in a new query single-cell dataset, allowing for comparisons between distinct datasets and even single-cell technologies. While CellHarmony matches each individual cell in a query dataset to a single cell in the reference, a single reference cell can be associated with many cells in the query. Although designed for scRNA-Seq, the method can be used for any dataset in which [ICGS](ICGS) was run in AltAnalyze. 

CellHarmony produces multiple outputs from it's analysis:
  1. Heatmap of classified cells against the reference in ICGS order (cells and genes)
  2. Heatmap of all reference and query cells in ICGS order
  3. Similarity scores derived from the [LineageProfilerIterate](LineageProfilerIterate) module of AltAnalyze.
  4. Differentially expressed genes directly comparing query and reference cells for each cell population (in progress).

All Results are saved to the query dataset folder (see DataPlots for heatmaps).

## Running ICGS Through the AltAnalyze Graphical Interface ##

First, download the latest version of AltAnalyze from Github or http://www.altanalyze.org. Install the appropriate species gene database when prompted. If starting with FASTQ or BAM files, see the main AltAnalyze documentation [here](http://altanalyze.readthedocs.io/en/latest/RunningAltAnalyze/#running-altanalyze-from-the-graphical-user-interface). 
  1. Open AltAnalyze and proceed to the main menu. Select your species and platform for analysis.
  2. Perform ICGS analysis on your query dataset as described [here](http://altanalyze.readthedocs.io/en/latest/RunningAltAnalyze/#running-altanalyze-from-the-graphical-user-interface). Find the final ICGS results in the "ICGS" folder within the project output directory. 
  3. Re-open AltAnalyze and.
  4. Differentially expressed genes directly comparing query and reference cells for each cell population (in progress).


## Running ICGS Through the command-line ##
